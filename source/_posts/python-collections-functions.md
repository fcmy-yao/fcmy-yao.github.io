---
title: Python 常用数据结构与函数：列表、字典与代码复用
date: 2026-12-21 16:00:00
categories:
  - Python 基础
tags:
  - Python
  - 数据结构
  - 函数
---

写稍复杂的程序时，光靠单个变量不够用，需要用容器来组织数据，并用函数把重复逻辑封装起来。本文介绍 Python 最常用的内置数据结构和函数写法。

## 1. 列表（list）

列表是有序、可变的集合，支持增删改查：

```python
fruits = ["apple", "banana", "cherry"]
fruits.append("orange")     # 末尾添加
fruits[1] = "blueberry"     # 修改元素
print(fruits[0])            # apple
print(fruits[-1])           # orange（负数索引从末尾开始）
print(len(fruits))          # 4
```

**列表推导式**是 Python 非常优雅的写法，可以用一行代码生成新列表：

```python
squares = [x * x for x in range(1, 6)]
print(squares)  # [1, 4, 9, 16, 25]
```

## 2. 元组（tuple）与集合（set）

- **元组 `tuple`**：有序但**不可变**，适合存放不希望被修改的数据（如坐标、配置项）。
- **集合 `set`**：无序且**元素唯一**，常用于去重和集合运算。

```python
point = (10, 20)

nums = [1, 2, 2, 3, 3, 3]
unique_nums = set(nums)
print(unique_nums)  # {1, 2, 3}
```

## 3. 字典（dict）

字典以 **键值对（key-value）** 存储数据，查询速度非常快：

```python
user = {
    "name": "Alice",
    "age": 22,
    "skills": ["Python", "Git"]
}

print(user["name"])                 # Alice
print(user.get("email", "未填写"))   # 安全取值，键不存在时返回默认值

for key, value in user.items():
    print(f"{key}: {value}")
```

## 4. 函数定义与参数

使用 `def` 定义函数，把独立的功能抽离出来，方便复用和维护：

```python
def greet(name, greeting="你好"):
    """返回一句问候语。"""
    return f"{greeting}，{name}！"

print(greet("Python"))          # 你好，Python！
print(greet("Alice", "早上好"))  # 早上好，Alice！
```

### 可变参数 `*args` 和 `**kwargs`

当函数需要接收不定数量的参数时，可以使用它们：

```python
def total(*numbers):
    return sum(numbers)

print(total(1, 2, 3, 4))  # 10
```

## 小结

- 顺序存储且会修改 → 用 **`list`**
- 顺序存储且不修改 → 用 **`tuple`**
- 需要去重或判重 → 用 **`set`**
- 键值映射查找 → 用 **`dict`**
- 重复逻辑封装 → 用 **`def` 函数**

熟练运用这几样工具，就能优雅地解决大部分日常编程与数据处理问题。
