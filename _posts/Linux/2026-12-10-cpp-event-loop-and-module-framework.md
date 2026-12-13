---
title: "C++事件驱动框架的四个基础设计：事件循环、定时调度、锁外回调与静态注册"
date: 2026-12-10 21:00:00 +0800
categories: [Linux]
tags: [cpp, linux, reactor, poll, concurrency, architecture]
---

## 1 前言

用C++17从零搭建一个不依赖第三方库的进程内通信框架，真正决定稳定性的不是业务接口长什么样，而是四个反复出现的工程问题：事件线程阻塞等待时如何被其他线程可靠叫醒，定时器在频繁取消时如何兼顾开销与精度，业务回调反向调用框架接口时如何避免死锁，以及自注册模块为何会在静态库链接后编译通过却在运行时凭空消失。

这四个问题在ACE、libevent、muduo、Clang等项目里都有对应的经典解法。

> - **ACE**：面向网络与并发通信的经典C++框架，Reactor模式的代表性工程实现。
> - **libevent**：轻量级跨平台事件通知C库，提供I/O多路复用与最小堆定时器管理。
> - **muduo**：基于Linux的C++网络库，采用事件循环模型与有序集合定时器队列。
> - **Clang**：LLVM旗下的C/C++编译器前端，其静态分析等组件采用静态自注册与锚点符号解决静态库链接问题。

下面的讨论以一个由`Application`、`IEventLoop`、`IMessageBus`、`ModuleRegistry`和`ITransport`组成的轻量框架为载体，逐一拆解其中的失败场景、实现方法与适用边界。文中代码片段均为类内部的核心实现节选，用来说明关键机制，并非可直接复制编译的完整程序。

```plantuml
@startuml
package "Core" {
  [Application] --> [IEventLoop]
  [Application] --> [IMessageBus]
  [Application] --> [ITransport]
  [Application] --> [ModuleRegistry]
}

package "EventLoop Backends (compile-time)" {
  [ReactorLoop (select)] ..|> [IEventLoop]
  [ReactorPollLoop (poll)] ..|> [IEventLoop]
  [QueueLoop (cv)] ..|> [IEventLoop]
  [ReactorLoop (select)] *-- [SelfPipe]
  [ReactorPollLoop (poll)] *-- [SelfPipe]
}

package "Modules" {
  [ModuleRegistry] ..> [IModule] : creates
  [IModule] --> [IMessageBus] : subscribe / publish
  [IModule] --> [IEventLoop] : scheduleTimer / post
}
@enduml
```

外部传输层`ITransport`的接收回调在`Application::run()`中被包装为`loop_->post(...)`，把异步输入切回事件循环线程再发布到`IMessageBus`。当所有业务发布和模块状态访问都切回事件循环线程时，模块内部通常不需要额外加锁。消息总线本身不会自动切换线程：`MessageBusImpl::publish()`在调用者线程同步执行，如果其他线程绕过`loop_->post(...)`直接发布消息，业务回调仍会并发执行。

## 2 事件循环的阻塞模型与跨线程唤醒

### 2.1 Reactor模式与条件变量队列

事件驱动循环的常见做法是把线程阻塞在操作系统多路复用调用上（如`select`或`poll`），待句柄就绪或超时后在当前线程分发回调。Douglas C. Schmidt在Reactor模式论文中将这一结构拆为同步事件多路复用器（Synchronous Event Demultiplexer）与分发器（Initiation Dispatcher）。如果场景只涉及纯内存任务而没有外部文件描述符，也可以用`std::mutex`配合`std::condition_variable`直接阻塞在任务队列上。

为让上层模块不感知底层等待方式，`IEventLoop`用六个虚接口统一入口，并在编译期按`COMM_LOOP_MODE`开关选择单一实现源文件参与链接：

```c++
// event_loop.hpp
class IEventLoop {
public:
    using Task = std::function<void()>;
    using Duration = std::chrono::milliseconds;

    virtual ~IEventLoop() = default;

    virtual bool init() = 0;
    virtual bool run() = 0;
    virtual void stop() = 0;

    virtual void post(Task task) = 0;
    virtual uint64_t scheduleTimer(Task cb, Duration delay, bool repeat) = 0;
    virtual void cancelTimer(uint64_t id) = 0;
};
```

三种后端（`REACTOR`、`REACTOR_POLL`、`QUEUE`）共用同一套Run-once状态机：`has_run_`拒绝重复进入`run()`；`stop_requested_`处理`stop()`早于`run()`到达的竞态，此时`run()`直接返回`true`而不进入睡眠；`active_`在`stop()`时置为`false`，拒收停机阶段新投递的任务和定时器。

| 维度                    | `ReactorLoop` (`REACTOR`)    | `ReactorPollLoop` (`REACTOR_POLL`) | `QueueLoop` (`QUEUE`)           |
| ----------------------- | ---------------------------- | ---------------------------------- | ------------------------------- |
| 阻塞调用                | `select`                     | `poll`                             | `std::condition_variable`       |
| 跨线程唤醒              | `SelfPipe`非阻塞管道         | `SelfPipe`非阻塞管道               | `cv_.notify_one` / `notify_all` |
| 定时器结构              | `std::set` + `unordered_map` | 懒删除最小堆 + `unordered_map`     | `std::set` + `unordered_map`    |
| `cancelTimer`容器复杂度 | `O(log N)`                   | 平均`O(1)`（最坏`O(N)`）           | `O(log N)`                      |
| 平台依赖                | POSIX fd                     | POSIX fd                           | 纯C++17标准库                   |

`QueueLoop`不依赖POSIX fd，适合纯内存调度或跨平台环境；`ReactorLoop`与`ReactorPollLoop`将跨线程唤醒统一为可读fd，便于后续在同一循环中继续监听socket或设备fd。与`select`相比，`poll`不受`FD_SETSIZE`上限约束，也无需每轮重新构造`fd_set`位图。

### 2.2 跨线程投递与SelfPipe封装

在Reactor循环中，事件线程可能正阻塞在`select`或`poll`里等待超时。其他线程此时调用`post()`、`scheduleTimer()`或`stop()`，仅把任务放进内存队列并不足以让阻塞的系统调用返回。常见解法是让任务队列保存真正要执行的工作，再配一对非阻塞管道专门负责提醒事件线程检查队列：生产者先在锁内入队，解锁后向管道写端写入一个字节；事件线程从`poll`醒来后排空管道，再取出队列里的全部任务执行。管道字节数不必与任务数一一对应，多次连续写入只需唤醒一次。

`ReactorPollLoop`的投递与主循环等待衔接如下：

```c++
// reactor_poll_loop.cpp
void post(Task task) override {
    if (!task) return;
    {
        std::lock_guard<std::mutex> lock(mutex_);
        if (!active_) return;
        task_queue_.push(std::move(task));
    }
    wake_pipe_.wake();
}

// run() 主循环核心片段
struct pollfd pfd {};
pfd.fd = wake_pipe_.readFd();
pfd.events = POLLIN;
const int ret = ::poll(&pfd, 1, computePollTimeoutMs());
if (ret > 0 && (pfd.revents & POLLIN) != 0) {
    wake_pipe_.drain();
}
flushPendingTasks();
```

`ReactorLoop`和`ReactorPollLoop`共用同一套管道管理逻辑，将其抽离为内部RAII类`detail::SelfPipe`（位于`self_pipe.hpp`），避免两处重复编写`pipe`/`fcntl`/`close`样板代码，并将并发前提集中到一处：

```c++
// self_pipe.hpp
inline bool SelfPipe::open() {
    if (isOpen()) {
        return true;
    }
    int fds[2] = {-1, -1};
    if (::pipe(fds) != 0) {
        return false;
    }
    for (int i = 0; i < 2; ++i) {
        int flags = ::fcntl(fds[i], F_GETFL, 0);
        if (flags == -1 || ::fcntl(fds[i], F_SETFL, flags | O_NONBLOCK) == -1) {
            ::close(fds[0]);
            ::close(fds[1]);
            return false;
        }
    }
    read_fd_ = fds[0];
    write_fd_ = fds[1];
    return true;
}

inline void SelfPipe::wake() const {
    const int fd = write_fd_;
    if (fd != -1) {
        const char byte = 'w';
        const ssize_t n = ::write(fd, &byte, 1);
        (void)n;  // 简化写法：忽略返回值；完整实现需区分EINTR、EAGAIN与其他错误
    }
}

inline void SelfPipe::drain() const {
    char buf[128];
    while (::read(read_fd_, buf, sizeof(buf)) > 0) {
    }
}
```

`open()`支持重复调用（已打开时直接返回`true`），对读写两端均先`F_GETFL`再叠加`O_NONBLOCK`，任一步失败即关闭两个fd，不留半初始化状态。写端非阻塞保证管道缓冲区满时`write`返回`EAGAIN`而不卡住生产者；读端非阻塞保证`drain()`在排空管道后立刻返回。示例里的`wake()`与`drain()`为了简短直接忽略了系统调用错误，但生产实现不能只用`EAGAIN`概括全部错误：`write()`遇到`EINTR`可能导致字节未写入、事件线程继续睡眠，应循环重试；仅`EAGAIN`/`EWOULDBLOCK`表示管道里已有唤醒字节可以忽略，`EBADF`/`EPIPE`等错误应明确上报。`drain()`同样应区分`EAGAIN`正常排空、`EINTR`重试、EOF以及其他读取错误。

`SelfPipe`本身不使用内部互斥锁，其线程安全依赖宿主事件循环遵守三条使用前提：

- `open()`与`close()`由宿主在外部锁或单线程析构阶段调用，不与`wake()`或`drain()`并发。
- `wake()`在`open()`前为空操作，打开后允许任意线程并发写入单字节。
- `drain()`仅在事件循环线程执行。

析构阶段同样存在顺序约束：`~ReactorLoop()`与`~ReactorPollLoop()`只调用`stop()`置位并唤醒，不负责`join`运行线程；成员`wake_pipe_`在析构函数体结束后才关闭fd。调用方必须确保`run()`及并发的`post()`/`stop()`均已返回再销毁事件循环，否则正在`poll`或`write`的线程可能访问到已关闭甚至已被内核复用的fd。

### 2.3 条件变量循环的提前唤醒条件

`QueueLoop`没有管道fd，直接通过`cv_.wait_until`等待最近一个定时器到期。假设当前事件线程正等待一个100ms后的定时器，另一线程插入了一个10ms后的定时器并调用`cv_.notify_one()`。如果`wait_until`的等待条件（predicate）只检查`stop_requested_`和任务队列非空，线程即使被唤醒也会判定条件不成立，继续睡满原来的100ms。解决办法是在条件里加上`timer_set_.begin()->first < next_expire`：

```c++
// queue_loop.cpp
if (task_queue_.empty() && !stop_requested_) {
    if (timer_set_.empty()) {
        cv_.wait(lock, [this]() {
            return stop_requested_ || !task_queue_.empty() || !timer_set_.empty();
        });
    } else {
        TimePoint next_expire = timer_set_.begin()->first;
        if (next_expire > Clock::now()) {
            cv_.wait_until(lock, next_expire, [this, next_expire]() {
                return stop_requested_ || !task_queue_.empty() ||
                       timer_set_.empty() || timer_set_.begin()->first < next_expire;
            });
        }
    }
}
```

当更早的10ms定时器插入后，`timer_set_.begin()->first < next_expire`立刻成立，`wait_until`提前返回，下一轮循环重新以10ms作为等待截止点。

## 3 定时器调度：有序集合与懒删除最小堆

事件循环的定时器容器通常在有序集合与二叉最小堆之间取舍。muduo的`TimerQueue`采用`std::set<std::pair<Timestamp, Timer*>>`（有序集合，常见实现为红黑树），插入、查找和删除均为`O(log N)`；libevent的`minheap-internal.h`采用侵入式二叉最小堆（`min_heap_t`），连续数组布局带来更好的缓存局部性，读取最早超时时间为`O(1)`，并通过在每个`struct event`中嵌入堆下标`min_heap_idx`实现`O(log N)`的任意节点删除。

C++标准库的`std::priority_queue`是非侵入式容器，不暴露内部下标，无法直接删除堆中任意元素。若不手写侵入式堆，可以采用“懒删除最小堆 + 哈希表 + 版本号”的组合：`timers_`哈希表保存有效定时器状态，`timer_heap_`小顶堆只存`{deadline, id, generation}`。取消定时器时只擦除`timers_`中的映射，容器操作复杂度为平均`O(1)`（最坏`O(N)`，且不含回调对象析构与锁竞争开销），堆中残留的旧节点延迟到读取堆顶时统一弹出丢弃：

```c++
// reactor_poll_loop.cpp
uint64_t scheduleTimer(Task cb, Duration delay, bool repeat) override {
    if (!cb) return 0;
    const Duration clamped = delay < Duration::zero() ? Duration::zero() : delay;
    const uint64_t id = next_timer_id_.fetch_add(1, std::memory_order_relaxed);
    const TimePoint deadline = Clock::now() + clamped;
    {
        std::lock_guard<std::mutex> lock(mutex_);
        if (!active_) return 0;
        constexpr uint64_t kInitialGen = 1;
        timers_.emplace(id, TimerEntry{clamped, repeat, kInitialGen, std::move(cb)});
        timer_heap_.push(HeapNode{deadline, id, kInitialGen});
    }
    wake_pipe_.wake();
    return id;
}

void cancelTimer(uint64_t id) override {
    std::lock_guard<std::mutex> lock(mutex_);
    // 仅删除映射项，堆中旧节点在弹出堆顶时惰性丢弃
    timers_.erase(id);
}
```

每次读取堆顶前调用`pruneStaleHeapTopLocked()`，只要堆顶节点的`id`已不在`timers_`中或`generation`与当前条目不匹配就直接`pop()`。`generation`版本号用来隔离同一`id`的不同触发轮次，防止残留节点误触发。

懒删除只是把堆清理开销从取消时延后到弹出时，并非消除了开销，同时引入了明确的空间边界：由于只清理堆顶，只要堆顶存在一个较早且持续有效的定时器，排在它后面的大量已取消远期节点就会一直滞留，堆大小可能显著超过有效定时器数量。在频繁创建并取消长周期定时器的场景里，需要增加兜底策略，例如当堆节点数超过有效条目数的固定倍数时重建堆。

将`steady_clock`的时间差传给`poll`的毫秒级`timeout`参数时，还会遇到截断导致的忙轮询。如果距离下一次到期只剩300微秒，直接向下取整为`0`毫秒会让`poll`立刻返回，循环在剩余300微秒内空转。`computePollTimeoutMs()`通过`(us + 999) / 1000`向上取整，并将上限截断到`INT_MAX`：

```c++
// reactor_poll_loop.cpp
int computePollTimeoutMs() {
    std::lock_guard<std::mutex> lock(mutex_);
    if (!task_queue_.empty() || stop_requested_) {
        return 0;
    }
    pruneStaleHeapTopLocked();
    if (timer_heap_.empty()) {
        return -1;
    }
    const auto now = Clock::now();
    const auto diff = timer_heap_.top().deadline - now;
    if (diff <= Duration::zero()) {
        return 0;
    }
    const auto us = std::chrono::duration_cast<std::chrono::microseconds>(diff).count();
    const long long ms = (us + 999) / 1000;
    if (ms > INT_MAX) {
        return INT_MAX;
    }
    return static_cast<int>(ms);
}
```

任务队列非空或已请求停止时返回`0`，确保本轮不睡眠；堆空时返回`-1`进入无限等待。这套微秒转毫秒的写法仍有一个亚微秒边界：`duration_cast<microseconds>(diff)`先向零截断，当`diff`是不足1微秒的正差值时，`us`为`0`，计算结果仍是`0`。在C++17中若想彻底规避这一截断，可以直接使用`std::chrono::ceil<std::chrono::milliseconds>(diff)`再将上限截断到`INT_MAX`。

## 4 锁外回调：锁不可组合性与重入安全

### 4.1 持锁调用未知代码的死锁根因

考虑消息总线持锁遍历订阅者列表的直观写法：

```c++
// bad_publish.cpp
void publish(const std::string& topic, const std::string& payload) {
    std::lock_guard<std::mutex> lock(mutex_);
    for (auto& entry : by_topic_[topic]) {
        entry->cb(topic, payload);  // 持锁调用外部回调：重入即死锁
    }
}
```

这段代码有两类死锁路径。单线程下，如果订阅者在`cb()`内部调用`publish()`转发下游消息，或调用`unsubscribe()`取消订阅，非递归`std::mutex`会直接自死锁（C++标准下属于未定义行为）；多线程下，如果`cb()`内部获取了业务模块自己的锁`L2`，而另一线程先持有`L2`再调用`bus.publish()`去拿`mutex_`，就会构成AB-BA锁序反转死锁。即便改用`std::recursive_mutex`也只能掩盖同线程重入，既解不了AB-BA死锁，还会让遍历期间修改容器引发迭代器失效。

Herb Sutter在《Effective Concurrency》系列（以及C++ Core Guidelines CP.22）中将其总结为锁不可组合性（locks do not compose）：永远不要在持锁期间调用未知代码——包括用户回调、函数指针、虚函数和模板参数方法。通用解法是把外部调用移出临界区，在锁内只做最小化的队列交换或快照拷贝，释放锁后再执行回调。

### 4.2 事件循环：队列交换与定时器二次校验

任务派发`flushPendingTasks()`的手法最直接：在锁内声明局部空队列`pending`，用`pending.swap(task_queue_)`在`O(1)`时间内取出全部待执行任务，解锁后再逐个执行并捕获异常，防止单个回调抛异常打断主循环。

定时器的锁外回调分三步完成：在锁内提取所有`deadline <= now`的到期项（一次性定时器顺手从`timers_`移除，周期定时器保留），释放锁后逐个执行回调，再重新加锁决定是否安排下一轮。在当前不复用`id`且每个周期定时器每轮只入堆一个节点的实现中，第三步里`timers_`条目是否仍存在是避免自取消后重排的直接条件，`generation`核对则进一步保证不会为旧轮次误重排，`active_`检查用来拦截回调内触发的`stop()`：

```c++
// reactor_poll_loop.cpp
void fireDueTimers() {
    struct DueItem { uint64_t id; uint64_t generation; Task callback; };
    std::vector<DueItem> due;
    {
        std::lock_guard<std::mutex> lock(mutex_);
        const auto now = Clock::now();
        while (!timer_heap_.empty()) {
            pruneStaleHeapTopLocked();
            if (timer_heap_.empty() || timer_heap_.top().deadline > now) break;
            const HeapNode node = timer_heap_.top();
            timer_heap_.pop();

            auto it = timers_.find(node.id);
            if (it == timers_.end() || it->second.generation != node.generation) continue;
            Task cb = it->second.callback;
            if (!it->second.repeat) timers_.erase(it);
            due.push_back(DueItem{node.id, node.generation, std::move(cb)});
        }
    }

    for (auto& item : due) {
        if (item.callback) {
            try {
                item.callback();
            } catch (const std::exception& e) {
                std::cerr << "[ReactorPollLoop] timer exception: " << e.what() << "\n";
            } catch (...) {
                std::cerr << "[ReactorPollLoop] unknown timer exception\n";
            }
        }
        std::lock_guard<std::mutex> lock(mutex_);
        auto it = timers_.find(item.id);
        if (it == timers_.end() || it->second.generation != item.generation) {
            continue;  // 回调内已取消，或一次性定时器已删除
        }
        if (!active_) {
            timers_.erase(it);
            continue;
        }
        ++it->second.generation;
        timer_heap_.push(HeapNode{Clock::now() + it->second.interval, item.id, it->second.generation});
    }
}
```

这里要明确取消的生效边界：二次校验发生在回调执行之后，取消尚未提取的定时器可以阻止触发，但已经进入本轮`due`列表的回调仍可能执行一次；周期定时器在回调内取消自己时，阻止的是下一轮重新入堆。重排时间使用`Clock::now() + interval`而非`old_deadline + interval`，即固定延迟（fixed-delay）语义：单次回调耗时超过周期时，不会在恢复后瞬间连续补发积压事件。

### 4.3 消息总线：快照拷贝与原子退订标志

`MessageBusImpl`维护两张哈希表：`by_id_`按`SubscriptionId`索引支持平均`O(1)`退订，`by_topic_`按主题分组保存`std::shared_ptr<Entry>`，空字符串`""`代表通配符订阅。`publish()`持锁将通配符列表与精确主题列表拷贝进局部`snapshot`，解锁后遍历分发。

快照隔离了容器修改，却引入了一个新边界：同一主题有订阅者A和B，A在回调中调用`unsubscribe(B)`，此时B的`Entry`已经在当前`publish()`的`snapshot`里。若不做二次过滤，已退订的B仍会收到本轮消息。解决办法是在每个`Entry`中嵌入`std::atomic<bool> active`标志，`unsubscribe()`持锁将其置为`false`（`memory_order_release`），锁外循环调用前以`memory_order_acquire`校验：

```c++
// message_bus.cpp
bool unsubscribe(SubscriptionId id) override {
    if (id == kInvalidSubscriptionId) return false;
    std::lock_guard<std::mutex> lock(mutex_);
    auto it = by_id_.find(id);
    if (it == by_id_.end()) return false;
    auto entry = it->second;
    entry->active.store(false, std::memory_order_release);
    by_id_.erase(it);

    auto topic_it = by_topic_.find(entry->topic);
    if (topic_it != by_topic_.end()) {
        auto& list = topic_it->second;
        list.erase(std::remove(list.begin(), list.end(), entry), list.end());
        if (list.empty()) by_topic_.erase(topic_it);
    }
    return true;
}

void publish(const std::string& topic, const std::string& payload) override {
    std::vector<std::shared_ptr<Entry>> snapshot;
    {
        std::lock_guard<std::mutex> lock(mutex_);
        auto append = [&](const std::string& key) {
            auto it = by_topic_.find(key);
            if (it != by_topic_.end()) {
                snapshot.insert(snapshot.end(), it->second.begin(), it->second.end());
            }
        };
        append("");
        if (!topic.empty()) append(topic);
    }

    // 锁外遍历：回调内重入publish或unsubscribe不会死锁
    for (const auto& entry : snapshot) {
        if (entry->active.load(std::memory_order_acquire)) {
            entry->cb(topic, payload);
        }
    }
}
```

这套机制的适用边界需要区分同线程与跨线程两种情况。在同线程重入中，订阅者A在回调里退订尚未执行的B，随后分发循环检查B的`active`标志即可跳过B；在跨线程场景下，发布线程可能先读到`active == true`，紧接着另一线程完成`unsubscribe()`，发布线程随后仍会进入`entry->cb`。因此`unsubscribe()`不等待正在执行中的回调结束，不能据此判断业务对象已可安全销毁；`shared_ptr`保证的只是订阅条目`Entry`在快照遍历期间不被释放，并不保证回调捕获的业务对象存活。

```plantuml
@startuml
participant "Publisher" as P
participant "MessageBusImpl" as B
participant "Subscriber A" as A
participant "Subscriber B" as S

P -> B : publish("echo.in", payload)
activate B
B -> B : lock(mutex_)
B -> B : snapshot = copy(wildcard + "echo.in")
B -> B : unlock(mutex_)

B -> A : entryA->active == true -> cb()
activate A
A -> B : unsubscribe(idB)
B -> B : lock(mutex_), entryB->active = false, erase, unlock
A -> B : publish("echo.out", reply)
B -> B : 独立snapshot分发（无死锁）
A --> B : return
deactivate A

B -> B : 检查 entryB->active == false，跳过调用
note right of S : 同线程下B尚未执行即被退订，跳过本轮
deactivate B
@enduml
```

## 5 模块静态注册、SIOF与静态库裁剪陷阱

### 5.1 显式注册、自注册与SIOF规避

插件化框架的模块装配常见两种模式：集中显式注册（`EXPLICIT`）在统一入口登记工厂函数，模块清单透明但每次新增模块都要修改中心文件；去中心化自注册（`STATIC_AUTO`）在模块源文件末尾放置匿名命名空间静态对象，利用全局构造函数在`main()`之前自动写入注册表。

去中心化自注册直接面临C++的静态初始化顺序惨案（Static Initialization Order Fiasco，SIOF）：标准只保证同一翻译单元内静态对象按定义顺序初始化，跨翻译单元的动态初始化顺序未定义。如果`ModuleRegistry`本身是另一个编译单元的全局对象，模块的静态注册器在`main()`前访问它时，可能落在注册表构造之前导致崩溃。

标准解法是Construct On First Use惯用法，在C++11中即线程安全的Meyers Singleton——把注册表放进`instance()`函数内部的局部`static`变量中：

```c++
// registry.cpp
ModuleRegistry& ModuleRegistry::instance() {
    static ModuleRegistry registry;
    return registry;
}
```

C++11标准保证控制流初次经过局部静态声明时完成构造且并发安全，从而解决注册表自身先于注册器构造的依赖问题。有了这层保证后，模块源文件里的自注册宏才能安全地写入注册表：

```c++
// registry.hpp
#if defined(COMM_REG_MODE_STATIC_AUTO)
#define COMM_REGISTER_MODULE(ModuleType)                                     \
    namespace {                                                              \
    struct AutoRegister_##ModuleType {                                       \
        AutoRegister_##ModuleType() {                                        \
            ::comm::ModuleRegistry::instance().registerModule<ModuleType>(); \
        }                                                                    \
    };                                                                       \
    static AutoRegister_##ModuleType g_auto_register_##ModuleType;           \
    }
#else
#define COMM_REGISTER_MODULE(ModuleType)
#endif
```

```c++
// module_register.cpp
void registerBuiltinModules() {
#if defined(COMM_REG_MODE_EXPLICIT)
    auto& reg = ModuleRegistry::instance();
    reg.registerFactory(&createEchoModule);
    reg.registerFactory(&createHeartbeatModule);
#endif
}
```

局部静态注册表只消除了“注册表尚未构造”的顺序依赖，并没有固定不同翻译单元之间的模块注册顺序。如果模块A的初始化依赖模块B，不能寄希望于静态注册顺序，必须通过`EXPLICIT`模式或显式启动顺序来规定启动次序。

### 5.2 静态库按需链接导致的静默丢弃

解决SIOF之后，`STATIC_AUTO`在链接阶段还有一个更隐蔽的工程陷阱。动态库（`.so`/`.dylib`）加载时会无条件执行库内所有全局构造函数，而静态库（`.a`/`.lib`）本质上是`.o`目标文件的归档，链接器只从中提取用于解析“当前未定义符号”的`.o`文件。在自注册模式下，主程序不直接引用模块里的任何符号，因此一旦把模块`.o`打进静态库，链接器会把整个模块目标文件静默丢弃——编译链接零警告，运行时注册表却为空。

强制链接自注册目标文件主要有三种工程方案：

| 方案                 | 做法                                                                                                                      | 优点                   | 代价                                         |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------- | ---------------------- | -------------------------------------------- |
| 链接器全量拉入       | GNU ld `--whole-archive`、Apple ld `-force_load`、MSVC `/WHOLEARCHIVE`（CMake 3.24+ `$<LINK_LIBRARY:WHOLE_ARCHIVE,...>`） | 模块代码无需改动       | 整库无差别拉入，可能增大体积或引发重复符号   |
| 锚点符号（Anchor）   | Clang静态分析框架的force-linker实现（配合`llvm::Registry`注册）：每个模块定义`volatile int`锚点，由中心头文件引用         | 精准按需拉入指定`.o`   | 仍需维护一份锚点清单                         |
| 模块源文件直编入目标 | 核心框架打静态库`comm_core`，模块源文件列表直接交给`add_executable`                                                       | 跨平台无链接器选项耦合 | 多个可执行目标复用模块时会重复编译模块源文件 |

中小型框架通常采用第三种方式：核心基础设施保留为静态库，将模块源文件列表`COMM_MODULE_SOURCES`直接编入可执行目标，确保每个模块`.o`无条件参与链接：

```cmake
# CMakeLists.txt
add_library(comm_core STATIC
    ${COMM_LOOP_SRC}
    src/core/registry.cpp
    src/core/application.cpp
    src/bus/message_bus.cpp
    src/transport/loopback_transport.cpp
    src/api/comm_c_api.cpp
)

# 模块源文件直接编入可执行目标，避免STATIC_AUTO模式下被静态库按需链接裁剪
set(COMM_MODULE_SOURCES
    src/modules/echo_module.cpp
    src/modules/heartbeat_module.cpp
    src/modules/module_register.cpp
)

add_executable(comm_demo src/demo_main.cpp ${COMM_MODULE_SOURCES})
target_link_libraries(comm_demo PRIVATE comm_core)
```

## 6 生命周期启停顺序与边界补充

前面四项设计由`Application::run()`串联成完整的启停路径。模块注册阶段只收集工厂函数，正常启动时依次完成事件循环初始化、将`transport_`的接收回调绑定为`loop_->post`转发并启动传输层、调用`ModuleRegistry::instance().createAll()`实例化全部模块、按实际列表顺序调用`onStart(*this)`，随后阻塞进入`loop_->run()`。

正常返回路径下，`loop_->run()`退出后先调用`transport_.stop()`并清空接收回调以停止新的传输投递，再按`modules_.rbegin()`到`modules_.rend()`的逆序调用`onStop(*this)`，使后启动的模块先退订总线与取消定时器。

```plantuml
@startuml
participant "Startup / main" as M
participant "ModuleRegistry" as R
participant "Application" as App
participant "ITransport" as T
participant "IModule[0..N-1]" as Mod
participant "IEventLoop" as L

alt STATIC_AUTO
  M -> R : 静态构造期自动注册工厂（main之前，跨TU顺序未定义）
else EXPLICIT
  M -> R : registerBuiltinModules() 显式注册
end

M -> App : run()
App -> L : init()
App -> T : setReceiveHandler(post->bus) & start()
App -> R : createAll()
App -> Mod : 按启动顺序调用 onStart(0 .. N-1)
App -> L : run()（阻塞直到 stop()）

L --> App : 正常返回
App -> T : stop() & setReceiveHandler(nullptr)
App -> Mod : 按实际启动逆序调用 onStop(N-1 .. 0)
App --> M : 返回
@enduml
```

这套启停顺序只在正常路径和约定前提下成立，有三点边界需要明确：

- 按实际启动顺序逆序停止，不等同于自动满足模块间依赖；存在依赖关系时必须显式规定启动顺序，不能依赖静态注册顺序。
- `onStart()`抛异常时当前实现不会对已启动的模块和传输层做自动回滚，启停回调应保持不抛异常，或在框架层补齐异常清理逻辑。
- `LoopbackTransport::stop()`只阻止后续投递，不等待已经拷贝出回调、正在执行中的`inject()`结束；销毁`Application`前仍需由调用方确保外部发送线程与正在执行的接收回调均已退出。

## references

1. Reactor: An Object Behavioral Pattern for Demultiplexing and Dispatching Handles for Synchronous Events (Douglas C. Schmidt) — https://www.dre.vanderbilt.edu/~schmidt/PDF/Reactor.pdf
2. libevent `minheap-internal.h` — https://github.com/libevent/libevent/blob/master/minheap-internal.h
3. muduo `TimerQueue.h` — https://github.com/chenshuo/muduo/blob/master/muduo/net/TimerQueue.h
4. Effective Concurrency: Avoid Calling Unknown Code While Inside a Critical Section (Herb Sutter) — https://herbsutter.com/2007/11/06/effective-concurrency-avoid-calling-unknown-code-while-inside-a-critical-section/
5. C++ Core Guidelines CP.22: Never call unknown code while holding a lock — https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rconc-unknown
6. Static Initialization Order Fiasco — https://en.cppreference.com/w/cpp/language/siof
7. Static Variables Initialization in a Static Library, Example — https://www.cppstories.com/2018/02/static-vars-static-lib/
8. Force-Linker Headers (Clang Documentation) — https://clang.llvm.org/docs/ScalableStaticAnalysis/developer-docs/ForceLinkerHeaders.html
9. /WHOLEARCHIVE (Include All Library Object Files) — https://learn.microsoft.com/en-us/cpp/build/reference/wholearchive-include-all-library-object-files?view=msvc-170
10. CMake `CMAKE_LINK_LIBRARY_USING_<FEATURE>` / `WHOLE_ARCHIVE` — https://cmake.org/cmake/help/latest/variable/CMAKE_LINK_LIBRARY_USING_FEATURE.html