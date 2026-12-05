# 定时器
> 解决空闲连接超时，心跳检测，请求超时，重连退避，日志轮转

## 1.定时器的两种实现
### 1.1 最小堆(Min-Heap)
```
所有定时器按"到期时间"排序，堆顶是最早到期的。
每次 epoll_wait 前，取堆顶的到期时间，作为 epoll_wait 的超时参数。

插入：O(log n)
删除：O(log n)
取最近到期：O(1)
```
### 1.2 时间轮(Timing Wheel)
```
把时间分成 N 个槽，每个槽是一个链表。
定时器按到期时间挂到对应槽上，指针每秒（或每 tick）转一格。

插入：O(1)
删除：O(1)
取最近到期：O(1)
```
---

## 2.定时器和epoll集成

### 2.1 epoll_wait的超时参数
```cpp
while (true) {
    // 1. 计算最近定时器还有多久到期
    int timeoutMs = timerQueue_.nextTimeoutMs();   // 没有定时器就 -1（永久阻塞）

    // 2. epoll_wait 带上超时
    int n = ::epoll_wait(epollFd_, events, 64, timeoutMs);

    // 3. 处理 epoll 事件
    for (int i = 0; i < n; ++i) { ... }

    // 4. 处理到期定时器
    timerQueue_.runExpired();
}
```
> 不需要改epoll注册，逻辑简单，每次循环都要算timeoutMs

### 2.2 timerFd注册进epoll
```cpp
int tfd = ::timerfd_create(CLOCK_MONOTONIC, TFD_NONBLOCK | TFD_CLOEXEC);
addEvent(tfd, EPOLLIN, kTimerId);

// epoll_wait 永久阻塞（-1），timerfd 到期时变成可读
int n = ::epoll_wait(epollFd_, events, 64, -1);

// 处理事件时，如果 id == kTimerId，读 timerfd 并跑到期定时器
```
> 精度更高，要注册fd，

| 考点 | 准备 |
| :--- | :--- |
|最小堆 vs 时间轮|能讲清场景差异|
|epoll_wait 超时怎么和定时器配合|能画 run() 的流程图|
|为什么用 steady_clock|能讲 NTP 调整的影响|
|取消定时器怎么实现|能讲延迟删除|
|定时器和 IO 事件的优先级|能讲“先 IO 后定时器”的理由|

## 3.最小堆实现
数据结构定义
```cpp
struct Timer{
    std::uint64_t id;                   //定时器唯一标识
    std::uint64_t expireMs;             //定时器过期时间（毫秒）
    std::function<void()> callback;     //定时器回调函数
};

/*用比较器判断谁应该排在后面a>b为true时,a排在b后面，所以b在堆顶*/
struct TimerCompare{
    bool operator()(const Timer& a, const Timer& b) const{
        return a.expireMs > b.expireMs;
    }
};
class TimerQueue{
public:
    TimerQueue() = default;
    ~TimerQueue() = default;
    TimerQueue(const TimerQueue&) = delete;
    TimerQueue& operator=(const TimerQueue&) = delete;

    std::uint64_t addTimer(std::uint64_t delayMs, std::function<void()> cb);  //添加定时器
    void cancelTimer(std::uint64_t id); //取消定时器
    int nextTimeoutMs(); //获取下一个定时器超时时间
    void runExpired(); //运行过期的定时器

private:
    std::priority_queue<Timer, std::vector<Timer>, TimerCompare> heap_;  //定时器最小堆
    std::unordered_set<std::uint64_t> cancelled_;       //取消的定时器id集合
    std::uint64_t nextId_ = 1;                                //定时器唯一标识
};
```
通过优先队列，将最小时间排前，回调函数通过lambda包装，用function，

---

```cpp
//时间:steady_clock
static std::uint64_t nowMs(){
    return std::chrono::duration_cast<std::chrono::milliseconds>(
        std::chrono::steady_clock::now().time_since_epoch()).count();
}
```
通过steady_clock定时

---

```cpp
//addTimer:添加定时器
std::uint64_t TimerQueue::addTimer(std::uint64_t delayMs, std::function<void()> cb){
    std::uint64_t id = nextId_++;
    std::uint64_t expire = nowMs() + delayMs;
    heap_.push(Timer{id, expire, std::move(cb)});
    return id;
}

void TimerQueue::cancelTimer(std::uint64_t id){
cancelled_.insert(id);
}

int TimerQueue::nextTimeoutMs(){
    while(!heap_.empty()&& cancelled_.count(heap_.top().id)){
        cancelled_.erase(heap_.top().id);
        heap_.pop();
    }
    if(heap_.empty()){
        return -1;
    }
    std::uint64_t now = nowMs();
    std::uint64_t expire = heap_.top().expireMs;
    return expire <= now ? 0 : static_cast<int>(expire - now);
}

void TimerQueue::runExpired(){
    std::vector<Timer> expired;
    auto now = nowMs();
    while(!heap_.empty() && heap_.top().expireMs <= now){
        Timer t = heap_.top();
        heap_.pop();
        if(cancelled_.erase(t.id) > 0){
            continue; //定时器已取消
        }
        expired.push_back(std::move(t));
    }

    for(auto& t : expired){
        t.callback();
    }
}
```
函数重要实现，取消定时器任务不是通过直接删掉实现的，只是做一个标记，在next与run时候，通过判断标志，不执行定时任务。

---

## 4.timing wheel实现

**核心思想：模拟时钟**
时间轮的设计灵感来源于现实中的时钟。一个基本的单层时间轮就像一个只有秒针的表盘。

- 轮子 (Wheel)：一个固定大小的数组，每个元素称为一个槽位 (Slot) 或桶 (Bucket)。

- 槽位 (Slot)：每个槽位代表一个时间范围，并挂载一个链表，用于存放该时间范围内到期的定时任务。

- 指针 (Pointer)：一个指向当前时间槽位的指针。系统通过一个Tick操作（如每10ms一次）来推动指针前进，当指针指向某个槽位时，就执行该槽位上链表中的所有任务。

