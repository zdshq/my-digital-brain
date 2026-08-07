# Python数据结构使用文档

  

本文档介绍Python中最常见的数据结构与使用方法，包含基础概念、创建方式、常用操作和典型场景。

  

## 1. 列表（list）

  

### 1.1 概念

  

- 有序、可变、可包含重复元素。

- 支持索引、切片、动态扩容。

  

### 1.2 创建

  

```python

nums = [1, 2, 3]

empty = []

mixed = [1, "a", True]

```

  

### 1.3 常用操作

  

```python

nums.append(4) # 尾部追加

nums.extend([5, 6]) # 追加多个元素

nums.insert(1, 10) # 指定位置插入

nums.pop() # 末尾弹出

nums.pop(0) # 指定位置弹出

nums.remove(2) # 删除第一个匹配值

nums.sort() # 原地排序

nums.reverse() # 反转

```

  

### 1.4 访问与切片

  

```python

first = nums[0]

last = nums[-1]

sub = nums[1:3]

step = nums[::2]

```

  

### 1.5 典型场景

  

- 需要保持顺序、频繁追加或遍历。

- 作为可变序列保存集合数据。

  

## 2. 元组（tuple）

  

### 2.1 概念

  

- 有序、不可变、可包含重复元素。

- 常用于固定结构或作为字典键。

  

### 2.2 创建

  

```python

point = (1, 2)

one = (1,) # 单元素元组需要逗号

empty = ()

```

  

### 2.3 常用操作

  

```python

x = point[0]

sub = point[0:2]

```

  

### 2.4 典型场景

  

- 用于表示结构固定的数据，如坐标、返回值。

- 作为字典键（可哈希）。

  

## 3. 字典（dict）

  

### 3.1 概念

  

- 键值对映射，键必须是可哈希类型。

- Python 3.7+ 保持插入顺序。

  

### 3.2 创建

  

```python

person = {"name": "Tom", "age": 18}

empty = {}

by_dict = dict(a=1, b=2)

```

  

### 3.3 常用操作

  

```python

person["age"] = 19

name = person.get("name")

unknown = person.get("missing", "N/A")

keys = person.keys()

values = person.values()

items = person.items()

person.update({"city": "Beijing"})

removed = person.pop("age")

```

  

### 3.4 遍历

  

```python

for k in person:

print(k, person[k])

  

for k, v in person.items():

print(k, v)

```

  

### 3.5 典型场景

  

- 快速查找、计数、映射关系。

- 保存结构化信息。

  

## 4. 集合（set）

  

### 4.1 概念

  

- 无序、元素唯一、可变。

- 支持集合运算。

  

### 4.2 创建

  

```python

s = {1, 2, 3}

empty = set()

```

  

### 4.3 常用操作

  

```python

s.add(4)

s.remove(2) # 元素不存在会抛异常

s.discard(10) # 元素不存在不报错

exists = 3 in s

```

  

### 4.4 集合运算

  

```python

a = {1, 2, 3}

b = {3, 4, 5}

union = a | b

inter = a & b

diff = a - b

sym = a ^ b

```

  

### 4.5 典型场景

  

- 去重、集合运算、成员关系测试。

  

## 5. 字符串（str）

  

### 5.1 概念

  

- 有序、不可变字符序列。

- 常用于文本处理。

  

### 5.2 创建

  

```python

text = "hello"

multiline = """line1

line2"""

```

  

### 5.3 常用操作

  

```python

upper = text.upper()

parts = text.split("e")

joined = "-".join(["a", "b"])

replaced = text.replace("h", "H")

```

  

### 5.4 访问与切片

  

```python

first = text[0]

sub = text[1:4]

```

  

### 5.5 典型场景

  

- 文本处理、格式化、日志输出。

  

## 6. 队列（collections.deque）

  

### 6.1 概念

  

- 双端队列，支持O(1)的头尾插入与删除。

- 适合队列、栈。

  

### 6.2 创建

  

```python

from collections import deque

q = deque([1, 2, 3])

```

  

### 6.3 常用操作

  

```python

q.append(4) # 右侧入队

q.appendleft(0) # 左侧入队

q.pop() # 右侧出队

q.popleft() # 左侧出队

```

  

### 6.4 典型场景

  

- BFS、消息队列、滑动窗口。

  

## 7. 堆（heapq）

  

### 7.1 概念

  

- 最小堆实现，适合优先队列。

  

### 7.2 创建与操作

  

```python

import heapq

h = [3, 1, 4]

heapq.heapify(h)

heapq.heappush(h, 2)

min_val = heapq.heappop(h)

```

  

### 7.3 典型场景

  

- 调度、取最小值、Top K问题。

  

## 8. 栈（list 或 collections.deque）

  

### 8.1 概念

  

- 后进先出（LIFO）。

  

### 8.2 使用list实现

  

```python

stack = []

stack.append(1)

stack.append(2)

top = stack.pop()

```

  

### 8.3 使用deque实现

  

```python

from collections import deque

stack = deque()

stack.append(1)

stack.append(2)

top = stack.pop()

```

  

### 8.4 典型场景

  

- 递归模拟、表达式求值、回溯算法。

  

## 9. 命名元组（collections.namedtuple）

  

### 9.1 概念

  

- 具名字段的不可变元组，提升可读性。

  

### 9.2 使用方法

  

```python

from collections import namedtuple

Point = namedtuple("Point", ["x", "y"])

p = Point(1, 2)

x = p.x

y = p[1]

```

  

### 9.3 典型场景

  

- 轻量结构体、只读记录。

  

## 10. 默认字典（collections.defaultdict）

  

### 10.1 概念

  

- 为不存在的键提供默认值。

  

### 10.2 使用方法

  

```python

from collections import defaultdict

counts = defaultdict(int)

counts["a"] += 1

```

  

### 10.3 典型场景

  

- 计数、分组、避免显式初始化。

  

## 11. 有序字典（collections.OrderedDict）

  

### 11.1 概念

  

- 保持插入顺序的字典（Python 3.7+ 普通dict已保持顺序）。

- 仍提供一些额外方法。

  

### 11.2 使用方法

  

```python

from collections import OrderedDict

od = OrderedDict()

od["a"] = 1

od["b"] = 2

last = od.popitem()

```

  

### 11.3 典型场景

  

- 需要显式顺序操作或迁移旧代码。

  

## 12. 计数器（collections.Counter）

  

### 12.1 概念

  

- 计数元素出现次数的字典子类。

  

### 12.2 使用方法

  

```python

from collections import Counter

c = Counter(["a", "b", "a"])

most = c.most_common(1)

```

  

### 12.3 典型场景

  

- 频率统计、Top K统计。

  

## 13. 总结建议

  

- 需要顺序且可变：list

- 需要顺序且不可变：tuple

- 需要映射：dict

- 需要去重或集合运算：set

- 需要双端队列：deque

- 需要优先队列：heapq

- 需要频率统计：Counter