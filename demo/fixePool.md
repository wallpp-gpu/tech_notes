# 内存池c++
## 1、内存池代码分析

> **注意** `*reinterpret_cast<void**>(block) = next;` 将block的指针的指针指向next， reinterpret表示不修改，*表示解引用

### 1.1内存池增加每个线程独立取内存块
由于线程多，一个个取不方便，用`allocateBatch`和`deallocateBatch`方便取内存。
```cpp
    std::size_t allocateBatch(void**out, std::size_t maxCount)noexcept{
        std::lock_guard<std::mutex> lock(mutex_);
        std::size_t n = 0;
        while(n < maxCount && freeList_ != nullptr){
            void* block = freeList_;
            freeList_ = *reinterpret_cast<void**>(block);
            out[n++] = block;
        }
        inUse_ += n;
        return n;
    }
    void deallocateBatch(void** blocks, std::size_t count)noexcept{
        if(blocks == nullptr || count == 0){
            return;
        }
        {
            std::lock_guard<std::mutex> lock(mutex_);
            for(std::size_t i = 0; i < count; ++i){
                void* block = blocks[i];
                *reinterpret_cast<void**>(block) = freeList_;
                freeList_ = block;
            }
            inUse_ -= count;
        }
    }
```
### 1.2内存池每个线程单独处理
由于多次锁操作，通过给每个线程安排好一个仓库，就是`localcache`，单独取块，仓库够就从仓库取，不够就从别的地方拿，但是要注意，线程结束时，要注意析构，避免拿不回不用的内存。
> 注意还内存，析构
析构函数，先转为数组，再调用owner全局池`deallocateBatch`
```cpp
LocalCache::~LocalCache(){
    if(owner != nullptr || count == 0) return;
    void* batch[kMaxLocal];  //栈上最大缓存local的块数
    std::size_t n = 0;       //当前local缓存的块数
    void* p = freeList;      //遍历指针
    while(p != nullptr && n < kMaxLocal){
        batch[n++] = p;
        p = *reinterpret_cast<void**>(p);  //转成数组
    }
    owner->deallocateBatch(batch, n);  //将local缓存的块归还给全局池
}
```
`thread_local LocalCache t_Cache;`
> `thread_local` 指这个变量每个线程都有一个独立副本
> `LocalCache` 变量的类型
> 生命周期：线程运行期间（线程创建时构造，线程退出时析构）

重写`allocate`
```cpp
    void* allocate()noexcept{
        //本地有缓存
        if(t_Cache.freeList != nullptr){
            void* block = t_Cache.freeList;
            t_Cache.freeList = *reinterpret_cast<void**>(block);
            --t_Cache.count;
            return block;
        }
        //本地缓存为空，从全局池获取一批块
        void* batch[LocalCache::kBatch];
        std::size_t n = allocateBatch(batch, LocalCache::kBatch);
        if(n == 0) return nullptr; //全局池没有空闲块

        void* result = batch[0];
        for(std::size_t i = 1; i < n; ++i){
            *reinterpret_cast<void**>(batch[i]) = t_Cache.freeList;
            t_Cache.freeList = batch[i];
        }
        t_Cache.count = n - 1;
        t_Cache.owner = this;  //设置归属的全局池
        return result;
    }
```
重写`deallocate`
```cpp
    void deallocate(void* p)noexcept{
        if(p == nullptr){
            return;
        }
        if(t_Cache.count < LocalCache::kMaxLocal){
            *reinterpret_cast<void**>(p) = t_Cache.freeList;
            t_Cache.freeList = p;
            ++t_Cache.count;
            return;
        }

        //本地缓存已满，将一批块归还给全局池
        void* batch[LocalCache::kBatch];
        std::size_t n = 0;
        while(n < LocalCache::kBatch && t_Cache.freeList != nullptr){
            batch[n++] = t_Cache.freeList;
            t_Cache.freeList = *reinterpret_cast<void**>(t_Cache.freeList); 
        }
        t_Cache.count -= n;
        deallocateBatch(batch, n);

        *reinterpret_cast<void**>(p) = t_Cache.freeList;
        t_Cache.freeList = p;
        ++t_Cache.count;
        
    }
```
对齐值`constexpr std::size_t kAlign = alignof(std::max_align_t);`

### 1.3增加SizeClassPool类
使用unique_ptr，可以自动delete，可以默认构造，可以动态创建，不用shared_ptr,因为不需要共享，这个更轻
```cpp
class SizeClassPool{
public:
    explicit SizeClassPool(std::size_t blocksPerClass = 1024);
    ~SizeClassPool();

    SizeClassPool(const SizeClassPool&) = delete;
    SizeClassPool& operator=(const SizeClassPool&) = delete;

private:
    std::array<std::unique_ptr<FixedPool>, kSizeClasses.size()> pools_;
};
```
仅仅是将不同的pool都创建一遍，然后通过class选择