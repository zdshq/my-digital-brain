# C++ STL常见容器的教学版底层代码骨架（带字段注释）

这份文档是前一篇“`C++ STL常见容器的底层实现：从连续内存、链表、红黑树到哈希表`”的配套代码版。

先说明边界：

- 下面写的是“教学版底层骨架”，目标是把内部数据结构看清楚
- 它不是某个标准库的完整源码，也不打算覆盖分配器传播、异常安全细节、迭代器调试模式等所有工程细节
- 但字段职责、数据组织方式、复杂度来源，我会按主流实现的稳定心智模型来写，避免写错方向

---

## 1. `array`：固定长度内嵌数组

```cpp
template<class T, std::size_t N>
struct array_like {
    T elems_[N];  // 真正存元素的固定长度数组；对象内部直接内嵌

    constexpr std::size_t size() const noexcept {
        return N; // 大小在编译期就固定
    }

    T* data() noexcept {
        return elems_; // 直接返回内部数组首地址
    }

    const T* data() const noexcept {
        return elems_;
    }
};
```

核心点：

- `array` 本体里就真的放着一段 `T[N]`
- 不需要 `capacity`
- 不会扩容

---

## 2. `vector`：动态连续数组

```cpp
template<class T>
struct vector_like {
    T* begin_; // 已分配连续存储的起点
    T* end_;   // 最后一个有效元素的后一个位置
    T* cap_;   // 当前这块连续存储的末尾后一个位置

    std::size_t size() const noexcept {
        return static_cast<std::size_t>(end_ - begin_);
    }

    std::size_t capacity() const noexcept {
        return static_cast<std::size_t>(cap_ - begin_);
    }

    T* data() noexcept {
        return begin_; // 底层连续存储首地址
    }

    const T* data() const noexcept {
        return begin_;
    }
};
```

这三个指针基本就是 `vector` 最核心的内部状态：

- `begin_` 到 `end_` 是已经构造好的有效元素
- `end_` 到 `cap_` 是已经分配好、但还没放元素的预留空间
- 容量不够时，通常会重新申请更大的连续存储，再把旧元素搬过去

### 2.1 `vector<bool>` 是一个特例

```cpp
struct vector_bool_like {
    unsigned long* blocks_;     // 位块数组；每一位通常表示一个 bool
    std::size_t size_bits_;     // 当前有效 bit 个数，也就是逻辑上的元素个数
    std::size_t capacity_bits_; // 当前总共可容纳多少 bit
};
```

说明：

- 普通 `vector<T>` 的心智模型是“连续的 `T` 数组”
- `vector<bool>` 常见实现会做位压缩，所以它不是“每个元素都是一个独立 `bool` 对象”的普通 `vector`

---

## 3. `basic_string`：连续字符存储，常带 SSO

很多实现中的 `basic_string` 可以近似看成下面这个样子：

```cpp
template<class CharT, std::size_t LocalCapacity = 15>
struct basic_string_like {
    CharT* data_;       // 当前字符区起点；小字符串时常指向 local_buf_
    std::size_t size_;  // 当前字符串长度；不含结尾的 '\\0'

    union {
        CharT local_buf_[LocalCapacity + 1];
        // 小字符串优化（SSO）时使用的本地缓冲区；
        // 这里多出来的 1 个位置通常留给结尾 '\\0'

        std::size_t allocated_capacity_;
        // 当字符串放在堆上时，这个字段记录堆缓冲区容量；
        // 容量通常不含结尾 '\\0'
    };

    bool is_local() const noexcept {
        return data_ == local_buf_;
        // 指针是否指向本地缓冲区，用来判断当前是否走 SSO
    }
};
```

这份骨架表达的是“主流实现常见思路”：

- 小字符串时直接放到对象内部，避免堆分配
- 大字符串时切换到堆上的连续字符区
- 始终保留连续存储语义，所以 `c_str()`、`data()` 这类接口才自然

---

## 4. `deque`：分段连续块 + 控制表

`deque` 不是“一整块大数组”，而是“很多小连续块 + 一张指针表”。

```cpp
template<class T>
struct deque_iterator_like {
    T* cur_;    // 当前元素位置
    T* first_;  // 当前缓冲块起始地址
    T* last_;   // 当前缓冲块末尾后一个位置
    T** node_;  // 指向控制表 map_ 中“当前缓冲块指针”所在的槽位
};

template<class T>
struct deque_like {
    T** map_;                      // 控制表；每个槽位指向一个固定大小的缓冲块
    std::size_t map_size_;         // 控制表槽位数量，不是元素个数
    deque_iterator_like<T> start_; // 第一个有效元素所在位置
    deque_iterator_like<T> finish_;// 最后一个有效元素后一个位置
};
```

为什么这样设计：

- 头尾插删时，不必像 `vector` 那样整体搬动全部元素
- 随机访问时，可以先定位到哪个块，再定位块内偏移
- 代价是结构比 `vector` 复杂，cache 连续性也通常差一些

---

## 5. `list`：双向链表 + 哨兵节点

```cpp
struct list_node_base {
    list_node_base* next_; // 后继节点
    list_node_base* prev_; // 前驱节点
};

template<class T>
struct list_node_like : list_node_base {
    T value_; // 节点里真正存的元素值
};

template<class T>
struct list_like {
    list_node_base sentinel_;
    // 哨兵节点，不存用户元素；
    // 空链表时，sentinel_.next_ 和 sentinel_.prev_ 都指向自己

    std::size_t size_;
    // 许多主流实现会缓存节点个数，便于 O(1) 返回 size()；
    // 但标准并不强制必须这样存
};
```

这类结构的特点：

- 任意已知位置插删很稳定，只改少量指针
- 元素不连续，随机访问差
- 每个节点有额外指针开销

---

## 6. `forward_list`：单向链表 + 头前节点

```cpp
struct forward_list_node_base {
    forward_list_node_base* next_; // 只保留后继指针
};

template<class T>
struct forward_list_node_like : forward_list_node_base {
    T value_; // 节点值
};

template<class T>
struct forward_list_like {
    forward_list_node_base before_begin_;
    // 头前哨兵节点；
    // 它本身不存用户元素，但 before_begin_.next_ 指向首节点

    // 注意：forward_list 通常不缓存 size_，
    // 这也是它比 list 更轻量、但能力也更弱的原因之一
};
```

---

## 7. 红黑树：`set` / `map` / `multiset` / `multimap` 的常见核心

### 7.1 红黑树基础节点

```cpp
enum class rb_color {
    red,   // 红节点
    black  // 黑节点
};

struct rb_tree_node_base {
    rb_color color_;            // 当前节点颜色
    rb_tree_node_base* parent_; // 父节点
    rb_tree_node_base* left_;   // 左孩子
    rb_tree_node_base* right_;  // 右孩子
};

template<class Value>
struct rb_tree_node_like : rb_tree_node_base {
    Value value_; // 节点里存的值；set 是 Key，map 是 pair<const Key, T>
};
```

### 7.2 红黑树头结点

```cpp
struct rb_tree_header_like {
    rb_tree_node_base header_;
    // 头结点/哨兵节点，本身不是普通数据节点；
    // 常见约定：
    // header_.parent_ = 根节点 root
    // header_.left_   = 整棵树里最小节点
    // header_.right_  = 整棵树里最大节点

    std::size_t node_count_; // 当前树里有多少个数据节点
};
```

### 7.3 一棵教学版有序树

```cpp
template<class Value, class Compare>
struct rb_tree_like {
    rb_tree_header_like impl_; // 挂着根、最左、最右、节点数
    Compare comp_;             // 比较器，决定有序规则
};
```

### 7.4 `set` / `map` 等只是“值类型和插入规则不同”

```cpp
template<class Key, class Compare>
struct set_like {
    rb_tree_like<Key, Compare> tree_;
    // 节点 value_ 就是 Key 本身
    // 不允许重复 key
};

template<class Key, class Compare>
struct multiset_like {
    rb_tree_like<Key, Compare> tree_;
    // 存储形态和 set 基本一样
    // 主要区别是允许等价 key 重复出现
};

template<class Key, class T, class Compare>
struct map_like {
    rb_tree_like<std::pair<const Key, T>, Compare> tree_;
    // 节点 value_ 是 pair<const Key, T>
    // 比较通常只看 pair.first，也就是 key
    // 不允许重复 key
};

template<class Key, class T, class Compare>
struct multimap_like {
    rb_tree_like<std::pair<const Key, T>, Compare> tree_;
    // 存储形态和 map 基本一样
    // 主要区别是允许等价 key 重复出现
};
```

关键点：

- `set` / `map` / `multiset` / `multimap` 常见底层形态几乎是一套树
- 真正主要不同的是“节点里存什么值”以及“是否允许重复 key”

---

## 8. 哈希表：`unordered_*` 的常见核心

### 8.1 哈希节点

```cpp
struct hash_node_base {
    hash_node_base* next_;
    // 单链下一个节点；
    // 发生哈希冲突时，同一个桶里的节点常用单链表串起来
};

template<class Value>
struct hash_node_like : hash_node_base {
    Value value_;              // 节点值；set 存 Key，map 存 pair<const Key, T>
    std::size_t cached_hash_;  // 许多实现会缓存 hash 值，减少重复计算；不是标准强制字段
};
```

### 8.2 哈希表骨架

```cpp
template<class Value, class Hash, class KeyEqual>
struct hashtable_like {
    hash_node_base** buckets_;
    // 桶数组；
    // 教学上可以理解成：每个 buckets_[i] 对应一个桶

    std::size_t bucket_count_; // 桶数量
    std::size_t size_;         // 当前元素个数

    float max_load_factor_;
    // 最大负载因子；
    // 一般 size_ / bucket_count_ 太大时，就要 rehash

    Hash hash_;         // 哈希函数对象
    KeyEqual key_equal_;// key 相等判定对象

    hash_node_base before_begin_;
    // 某些实现（例如 libstdc++）会额外放一个头前哨兵，
    // 方便统一维护前向链和插删逻辑
};
```

### 8.3 `unordered_*` 只是值类型和重复 key 规则不同

```cpp
template<class Key, class Hash, class KeyEqual>
struct unordered_set_like {
    hashtable_like<Key, Hash, KeyEqual> table_;
    // 节点 value_ 就是 Key
    // 不允许重复 key
};

template<class Key, class Hash, class KeyEqual>
struct unordered_multiset_like {
    hashtable_like<Key, Hash, KeyEqual> table_;
    // 存储形态与 unordered_set 基本一样
    // 主要区别是允许重复 key
};

template<class Key, class T, class Hash, class KeyEqual>
struct unordered_map_like {
    hashtable_like<std::pair<const Key, T>, Hash, KeyEqual> table_;
    // 节点 value_ 是 pair<const Key, T>
    // 不允许重复 key
};

template<class Key, class T, class Hash, class KeyEqual>
struct unordered_multimap_like {
    hashtable_like<std::pair<const Key, T>, Hash, KeyEqual> table_;
    // 存储形态与 unordered_map 基本一样
    // 主要区别是允许重复 key
};
```

需要特别注意：

- “桶数组 + 冲突链”是核心思想
- 但不同标准库在桶怎么指、是否缓存 hash、rehash 策略上都可能不同

---

## 9. 容器适配器：`stack` / `queue` / `priority_queue`

这些通常不是重新发明一种全新的底层存储，而是“拿现成容器包一层接口”。

### 9.1 `stack`

```cpp
template<class T, class Container>
struct stack_like {
    Container c_;
    // 真正存数据的底层容器；
    // 默认常见选择是 deque，也可以是 vector 或 list
};
```

### 9.2 `queue`

```cpp
template<class T, class Container>
struct queue_like {
    Container c_;
    // 真正存数据的底层容器；
    // 默认常见选择是 deque，也常可替换成 list
};
```

### 9.3 `priority_queue`

```cpp
template<class T, class Container, class Compare>
struct priority_queue_like {
    Container c_;
    // 底层顺序容器；
    // 默认常见选择是 vector，用来存堆的数组表示

    Compare comp_;
    // 比较器；
    // 配合堆算法决定“谁在堆顶”
};
```

补一句最关键的话：

- `priority_queue` 的“底层结构重点”其实是“堆”
- 常见实现里，这个堆通常放在一个 `vector` 里

---

## 10. 一张代码版总表

```cpp
// array
template<class T, std::size_t N>
struct array_like {
    T elems_[N];
};

// vector
template<class T>
struct vector_like {
    T* begin_;
    T* end_;
    T* cap_;
};

// string
template<class CharT, std::size_t LocalCapacity = 15>
struct basic_string_like {
    CharT* data_;
    std::size_t size_;
    union {
        CharT local_buf_[LocalCapacity + 1];
        std::size_t allocated_capacity_;
    };
};

// deque
template<class T>
struct deque_iterator_like {
    T* cur_;
    T* first_;
    T* last_;
    T** node_;
};

template<class T>
struct deque_like {
    T** map_;
    std::size_t map_size_;
    deque_iterator_like<T> start_;
    deque_iterator_like<T> finish_;
};

// list
struct list_node_base {
    list_node_base* next_;
    list_node_base* prev_;
};

template<class T>
struct list_node_like : list_node_base {
    T value_;
};

template<class T>
struct list_like {
    list_node_base sentinel_;
    std::size_t size_;
};

// forward_list
struct forward_list_node_base {
    forward_list_node_base* next_;
};

template<class T>
struct forward_list_node_like : forward_list_node_base {
    T value_;
};

template<class T>
struct forward_list_like {
    forward_list_node_base before_begin_;
};

// red-black tree
enum class rb_color { red, black };

struct rb_tree_node_base {
    rb_color color_;
    rb_tree_node_base* parent_;
    rb_tree_node_base* left_;
    rb_tree_node_base* right_;
};

template<class Value>
struct rb_tree_node_like : rb_tree_node_base {
    Value value_;
};

struct rb_tree_header_like {
    rb_tree_node_base header_;
    std::size_t node_count_;
};

// hash table
struct hash_node_base {
    hash_node_base* next_;
};

template<class Value>
struct hash_node_like : hash_node_base {
    Value value_;
    std::size_t cached_hash_;
};

// adapters
template<class T, class Container>
struct stack_like {
    Container c_;
};

template<class T, class Container>
struct queue_like {
    Container c_;
};

template<class T, class Container, class Compare>
struct priority_queue_like {
    Container c_;
    Compare comp_;
};
```

---

## 11. 这份代码版资料保证“正确”的范围

这里的“正确”指的是：

- `array` 的固定内嵌数组模型是对的
- 普通 `vector<T>` 的三指针动态连续存储模型是对的
- `deque` 的“控制表 + 多个缓冲块”模型是对的
- `list` / `forward_list` 的链表模型是对的
- `set` / `map` / `multiset` / `multimap` 的红黑树模型是对的
- `unordered_*` 的哈希桶 + 节点链模型是对的
- `stack` / `queue` / `priority_queue` 的“适配器包底层容器”模型是对的

这里“不保证逐字一致”的地方是：

- `vector` 扩容倍率
- `string` 的 SSO 容量
- `deque` 每个缓冲块大小
- 哈希表桶里究竟存“首节点”还是“前驱节点”
- 是否缓存 `size`
- 是否缓存 hash 值

这些本来就属于标准库实现细节，不是标准强制统一的部分。

---

## 12. 这份代码骨架主要参考了哪些主流实现思路

本机可直接核对到的 libstdc++ 头文件包括：

- `/usr/include/c++/11/bits/stl_vector.h`
- `/usr/include/c++/11/bits/basic_string.h`
- `/usr/include/c++/11/bits/stl_deque.h`
- `/usr/include/c++/11/bits/stl_list.h`
- `/usr/include/c++/11/bits/forward_list.h`
- `/usr/include/c++/11/bits/stl_tree.h`
- `/usr/include/c++/11/bits/hashtable.h`
- `/usr/include/c++/11/bits/hashtable_policy.h`
- `/usr/include/c++/11/bits/stl_stack.h`
- `/usr/include/c++/11/bits/stl_queue.h`

如果后面你愿意，我还可以继续把这份文档再升级成下一版：

- 给每个容器再补“插入 / 删除 / 查找时到底改了哪些指针”的代码
- 给红黑树补旋转代码
- 给哈希表补 rehash 代码
- 给 `priority_queue` 补 `push_heap` / `pop_heap` 的数组实现
