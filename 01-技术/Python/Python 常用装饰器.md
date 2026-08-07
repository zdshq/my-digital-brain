你问的是 **Python 里系统自带的常用“修饰符”**。  
在 Python 里一般叫 **decorator（装饰器）**。

我给你按“最常用 + 必须掌握”的层级整理一下（偏工程视角）。

---

# 一、函数 / 方法常用装饰器

---

## 1️⃣ `@staticmethod`

把类里的函数变成**普通函数**，不需要 `self`。

```python
class A:
    @staticmethod
    def add(x, y):
        return x + y
```

特点：

- 不接收 `self`
    
- 不接收 `cls`
    
- 只是放在类命名空间里
    

适合：工具函数。

---

## 2️⃣ `@classmethod`

第一个参数是 `cls`，表示类本身。

```python
class A:
    count = 0

    @classmethod
    def increment(cls):
        cls.count += 1
```

特点：

- 可以修改类变量
    
- 常用于“工厂模式”
    

---

## 3️⃣ `@property`

把方法变成“属性访问形式”。

```python
class User:
    def __init__(self, age):
        self._age = age

    @property
    def age(self):
        return self._age
```

调用方式：

```python
u.age   # 而不是 u.age()
```

优点：

- 控制访问
    
- 延迟计算
    
- 做校验
    

---

## 4️⃣ `@xxx.setter`

配合 `@property` 使用：

```python
class User:
    def __init__(self, age):
        self._age = age

    @property
    def age(self):
        return self._age

    @age.setter
    def age(self, value):
        if value < 0:
            raise ValueError("invalid")
        self._age = value
```

---

## 5️⃣ `@abstractmethod`

来自标准库里的 **abc**

用于定义抽象类：

```python
from abc import ABC, abstractmethod

class Base(ABC):
    @abstractmethod
    def run(self):
        pass
```

子类必须实现 `run()`。

---

# 二、缓存相关（非常常用）

---

## 6️⃣ `@lru_cache`

来自 **functools**

```python
from functools import lru_cache

@lru_cache(maxsize=128)
def fib(n):
    if n < 2:
        return n
    return fib(n-1) + fib(n-2)
```

作用：

- 自动缓存函数结果
    
- 大幅提升递归性能
    

---

## 7️⃣ `@cache`（Python 3.9+）

也是来自 `functools`。

```python
from functools import cache
```

等价于：

```python
lru_cache(maxsize=None)
```

---

## 8️⃣ `@wraps`

用于写自定义装饰器时保留原函数信息。

```python
from functools import wraps

def timer(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs)
    return wrapper
```

否则：

- `__name__`
    
- `__doc__`
    

都会丢失。

---

# 三、数据类相关

---

## 9️⃣ `@dataclass`

来自 **dataclasses**

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int
```

自动生成：

- `__init__`
    
- `__repr__`
    
- `__eq__`
    

非常适合做结构体。

---

# 四、类型提示相关（偏高级）

---

## 🔟 `@overload`

来自 **typing**

用于类型系统，不参与运行。

---

# 五、测试相关

---

## `@pytest.mark.xxx`

来自 **pytest**

用于测试标记（虽然不是标准库，但很常见）。

---

# 六、总结（核心必会）

如果你只记 6 个：

- `@staticmethod`
    
- `@classmethod`
    
- `@property`
    
- `@abstractmethod`
    
- `@lru_cache`
    
- `@dataclass`
    

就已经覆盖 90% 实战场景。

---

如果你愿意，我可以：

- 给你画一张“装饰器本质执行流程图”
    
- 用底层函数对象机制讲清楚装饰器原理
    
- 或者结合你之前问的 metaclass 再往上升一层讲
    

你现在是想系统整理一遍 Python OOP 体系吗？