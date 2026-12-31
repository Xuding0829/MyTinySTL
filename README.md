# MyTinySTL · 手写 STL 组件练习

一个用 C++ 模板手写 STL 组件的仓库（约 2500 行）：从空间配置器、迭代器、算法到 `vector`、`deque`、`stack`、`multimap`，每个组件都配有一个独立的测试程序，用来理解和练习 STL 的底层实现。

## 📦 组件一览

### 基础设施

| 文件 | 内容 |
| --- | --- |
| `alloc.h` | `mystd` 命名空间下的一级空间配置器 `malloc_alloc_template`，包含 `allocate` / `reallocate` / `deallocate` 与内存不足（OOM）处理回调 |
| `construct.h` | 对象构造与析构的封装 |
| `uninitialized.h` | 未初始化内存区间上的填充、拷贝等操作 |
| `type_traits.h` | 类型萃取（POD 判断等编译期分派） |
| `iterator.h` | 迭代器分类与 `iterator_traits` |
| `algorithm.h` | 基础算法（`swap`、`copy`、`fill` 等） |
| `pair.h` | `pair` 键值对 |
| `allocator.h` | 汇总配置器相关头文件 |

### 容器

| 文件 | 容器 | 实现方式 |
| --- | --- | --- |
| `myvector.h` | `MyVector<T>` | 动态数组，容量不足时按 2 倍扩容 |
| `deque.h` | `Deque<T>` / `DequeNode` / `DequeIterator` | 双向链表 + 迭代器 |
| `Mystack.h` | `Mystack<T>` | 链表栈（`push` / `pop` / `top` / `empty` / `size`） |
| `MyMultimap.h` | `MyMultimap<K, T>` | 基于 `std::map<Key, std::multimap<Key, T>>` 的封装 |

### 测试程序

`myvector_test.cpp`、`deque_test.cpp`、`Mystack_test.cpp`、`algorithm_test.cpp`、`MyMultimap_test.cpp`，每个文件是一个独立的 `main` 程序。

## 🚀 编译运行

每个测试都是独立程序，编译时不要同时加入多个测试文件：

```bash
# 以 vector 测试为例，在仓库根目录执行
g++ -std=c++11 myvector_test.cpp -o test_vector && ./test_vector

g++ -std=c++11 deque_test.cpp -o test_deque && ./test_deque
g++ -std=c++11 Mystack_test.cpp -o test_stack && ./test_stack
g++ -std=c++11 algorithm_test.cpp -o test_algorithm && ./test_algorithm
g++ -std=c++11 MyMultimap_test.cpp -o test_multimap && ./test_multimap
```

> 部分源码文件的中文注释为 GBK 编码，如出现乱码可用 GBK/GB18030 打开；代码本身为纯 ASCII，不影响编译。
