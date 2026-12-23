## List 列表

- 数据类型可以是任意类型的

### 定义空列表

```python
my_list = []

my_list = list()
```

### 修改列表中数据

```python
my_list4 = [1, 3.14, 'isaac', 'True']

my_list4[1]

my_list4[-1]

my_list4[2] = 18 #列表可以通过下标修改其中的数据，也可以进行查询；字符串不能使用下标修改其中的数据，只能查询
```

### 遍历

```python
#方法1

for i in my_list:

​	print(i)

#方法2

j = 0

while j < len(my_list):

​	print(my_list[j])

​	j += 1
```

### 向列表中添加数据（增）

- 列表.append(数据)

#向列表尾部追加数据

- 列表.insert(index, 数据)

#在指定的下标位置进行数据添加

- 列表.extend(可迭代对象)

#会将可迭代对象中的数据逐个添加到原列表的末尾

```python
my_list.extend('hel')  #['h', 'e', 'l']

my_list.extend([1, 'hello', 3.14])  #[1, 'hello', '3.14']
```

- 方法三可以将列表合并，而方法一和方法二都只能逐个添加数据，要么是数据尾部，要么是指定位置，但是都只能单个数据添加，而方法三可以多个数据列表合并。



### 列表中数据查询操作（查）

#### 1.查询下标

```python
num = my_list.index(3.14)   #返回列表中数据对应的下标
```

#### 2.统计出现的次数

```python
num = my_list.count(1)  #次数
```

#### 3.是否存在

```python
num = 3.14 in my_list  #True/False

num = 3.14 not in my_list #True/False
```



### 列表中的删除操作（删）

```python
my_list.remove(数据)

#根据数据值删除列表中元素

my.list.pop(下标)

#根据下标删除数据，不写下标默认删除最后一个数据

my_list.pop(2)

#删除下标为2的数据

del my_list[1]

#删除下标为1的数据
```

- 删除的数据不存在或者下标不存在，会报错



### 列表排序和逆置 (排序)

- 对列表中的数据进行排序，前提列表中数据的类型是一样的

```python
#方法1：

列表.sort() #默认是从小到大排序，即升序

my_list.sort(reverse=True)  #通过reverse=True，从大到小排序

#方法2：

my_list1 = sorted(my_list)

my_list2 = sorted(my_list, reverse = True)

sorted(列表)排序，不会在原列表中排序，会得到一个新的列表

#方法3：

my_list4 = my_list[ : : -1] #得到一个新的列表,切片会创建一个新的列表对象(浅拷贝), 原列表保持不变。

#方法4：

#在原列表直接逆置，列表.reverse()

my_list3.reverse()
```

### 列表嵌套

```python
school_names[1]  #第2个元素集合

school_names[1][1]  #第二行第二个元素

#枚举
for schools in school_names:
    
​	for name in schools:
    
​		print(name)
```

## Tuple 元组

- 元组和列表非常相似，都可以存放多个数据，可以存放不同数据类型的数据
- 不同点：列表使用[], 元组使用() 定义
- **列表中的数据可以修改，元组中的数据不能被修改**

#### 定义空元组

```python
my_tuple = ()

my_tuple2 = tuple()
```

#### 定义一个数据元素的元组

```python
my_tuple3 = tuple(3, )
```

单个元素，后面必须要有，


