## Set 集合

- set集合属于容器类型的一种，其元素特点为：无序，唯一。无序指的是存取顺序不一致。
- 应用场景为：去重

### 定义集合

```python
set1 = {10, 2, 'c', 'a'}

set2 = set()

set3 = {} #这是在定义字典
print(f'set1: {set1}')
```



## 容器小结 Container summary

### 容器类型

- 字符串 str
- 列表 list
- 元组 tuple
- 字典 dict
- 集合 set

### 公共运算符

- +: 合并，可以作用于：字符串，列表，元组
- *: 复制，可以作用于字符串，列表，元组
- in/not in:  在/不在，可以作用于字符串，列表，元组，字典，集合 （集合只能判断是否包含这键）

### 公共函数

- len(): len(list1)
- del() 或者del: del list1[0]
- max(): max(list1)
- min(): min(list1)
- range(start, end, step): 生成数据
- enumerate()：基于可迭代类型，生成 **下标+元素**的方式
