## 字典 Dictionary

### 定义空字典

```python
my_dict = {}

my_dict1 = dict()
```

- 字典中的key可以是字符串类型和数字类型（int, float），不能是列表； value值可以是任何类型

```python
my_dict = {

​	'name' : 'isaac',

​	'age' : 18,

​	'like' : ['learning', 'shopping', 'gaming'],

​	1 : [2, 5, 8]

}
```

### 字典的访问（查）

- 字典中没有下标的概念，使用key值访问对应的value值

```python
#方法一：
my_dict['name']

my_dict['like'][1] #like对应的key是列表[1]表示第二个元素，这实际上类似于二维数组的概念，key是第一维，列表中元素是第二维度

#方法二
my_dict.get('gender','male') #如果key值存在，则返回key对应的value，如果key不存在，返回默认值，也就是第二个参数，如'male'
```

```python
#字典长度
len(my_dict)
```



### 字典中添加和修改数据（改）

```python
my_dict['age']= 18 #key值不存在，添加

my_dict['age'] = 19 #key值存在，修改
```

需要注意：key值的1和1.0代表同一个key值

```python
my_dict[1] = 'int'

my_dict[1.0] = 'float'
```

### 字典中删除数据 (删)

```python
del my_dict[1] #根据key值删除

result = my_dict.pop('age')  #根据key值进行删除，返回值是删除的key对应的value值

my_dict.clear()  #字典.clear()  清空，删除所有的键值对

del my_dict #直接删除这个字典，后面不能再使用这个字典了，这个变量后面不能再使用
```



### 字典遍历数据

```python
方法一：for循环直接遍历字典，遍历的是字典的key值

for key in my_dict:

​	print(key, my_dict[key])

方法二：字典.keys  #获取字典中所有的key值，得到dict_keys类型，可以使用list()进行类型转换成list，但也可以直接用for循环遍历

result = my_dict.keys()

for i in result:

​	print(i, my_dict[i])

方法三：字典.values  #获取字典所有的value值，类型是dict_values

value_results = my_dict.values()

for value in value_results:

​	print(value)

方法四：字典.items() #获取字典中所有的键值对，类型是dict_items，key，value组成的元组类型

items = my_dict.items()

for item in items:

​	print(item[0], item[1])

for k, v in my_dict.items():

​	print(k, v)
```

### enumerate函数

- enumerate函数可以将迭代序列中元素所在的下标和具体元素数据组合在一起，变成元组

```python
my_list = ['name', 'age', 'hobby', 1, 3.14]

for j in enumerate(my_list):

​	print(j) 	#(0,'name') (1, 'age') (2, 'hobby') (3, 1) (4 3.14)
```



## 公共方法

- +： 支持字符串，列表，元组进行操作，得到一个新的容器
- *整数： 复制，支持字符串，列表，元组进行操作，得到一个新的容器
- in/not in: 判断存在或者是不存在，支持字符串，列表，元组，字典进行操作，注意：如果是字典的话，判断的是key是否存在或不存在
- max/min: 对于字典来说，比较的是字典的key值的大小
