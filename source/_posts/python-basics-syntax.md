---
title: Python 入门基础：变量、数据类型与流程控制
date: 2026-12-21 16:10:00
categories:
  - Python 基础
tags:
  - Python
  - 编程入门
---

Python 以语法简洁、可读性强著称，非常适合作为入门语言。本文梳理最核心的基础概念：**变量、常见数据类型、条件判断与循环**。

## 1. 变量与赋值

在 Python 中，变量不需要提前声明类型，直接赋值即可使用：

```python
name = "Alice"
age = 22
height = 1.68
is_student = True
```

使用 `type()` 可以查看变量的实际类型：

```python
print(type(name))        # <class 'str'>
print(type(age))         # <class 'int'>
print(type(height))      # <class 'float'>
print(type(is_student))  # <class 'bool'>
```

## 2. 常见基础数据类型

| 类型 | 示例 | 说明 |
| --- | --- | --- |
| `int` | `42`, `-7` | 整数 |
| `float` | `3.14`, `0.5` | 浮点数（小数） |
| `str` | `"hello"`, `'Python'` | 字符串 |
| `bool` | `True`, `False` | 布尔值 |
| `None` | `None` | 空值，表示“没有值” |

字符串格式化推荐使用 **f-string**，直观且高效：

```python
print(f"你好，我是 {name}，今年 {age} 岁。")
```

## 3. 条件判断（if / elif / else）

Python 使用**缩进**（通常 4 个空格）来划分代码块：

```python
score = 85

if score >= 90:
    print("优秀")
elif score >= 60:
    print("及格")
else:
    print("需要加油")
```

常见比较运算符：`==`（等于）、`!=`（不等于）、`>`、`<`、`>=`、`<=`；逻辑运算符：`and`、`or`、`not`。

## 4. 循环结构

### `for` 循环

常用于遍历序列或配合 `range()` 指定次数：

```python
for i in range(5):
    print(f"第 {i + 1} 次循环")
```

### `while` 循环

在条件为 `True` 时持续执行，注意避免死循环：

```python
count = 3
while count > 0:
    print(count)
    count -= 1
print("出发！")
```

在循环中可以使用 `break` 提前结束循环，用 `continue` 跳过当前这一次迭代。

## 小结

掌握变量、基本类型、条件分支和循环后，就已经能够写出不少实用的小脚本了。下一篇会继续介绍 Python 最常用的数据结构（列表、字典、集合）和函数封装。
