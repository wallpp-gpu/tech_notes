# C++ 资源管理：分配、生命周期与所有权

并发场景中的任务所有权见 [线程池笔记](thread-pool.md)。

## malloc与new
malloc/free 是 C 风格动态内存管理接口，malloc 返回原始内存，不负责 C++ 对象构造和析构；new/delete 是 C++ 对象创建与销毁表达式，new 会构造对象，delete 会调用析构函数。二者不能随意混用。
悬空指针对象已经不存在了，野指针是不知道指向哪里。
**智能指针：**`std::unique_ptr<MyClass> p = std::make_unique<MyClass>();`离开作用域自动析构。
`std::unique_ptr<T>`独占所有权，可以move转移所有权
`auto p1 = std::make_shared<Device>(); auto p2 = p1;`多个对象共享同一块资源的所有权，也是资源管理问题
