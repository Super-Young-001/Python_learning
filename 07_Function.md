## 函数 Function

### 函数定义与调用

```python
def 函数名():

​	代码(函数体)

函数名()
```

### 函数的文档说明

```python
def func():
​	"""
this function prints "hello world"
​	"""

​	print(’hello world‘)

func()
```

### 函数的参数

- 形式参数和实际参数的区别

- 局部变量和全局变量的区别（在函数内部可以访问全局变量，如果想要**修改全局变量的值**，需要使用global关键字声明）
- 局部变量如果想要在函数体之外访问或继续使用，可以使用return进行返回（程序遇到return，会终止/结束执行）
- return返回多个数据值，默认是以**元组**的形式进行返回的

```python
result = func(10, 20)
print(result[0], result[1])

#位置参数，函数传入参数按顺序，且不写参数名
def user_info(name, age, address):
    print(f'name: {name}, age: {age}, address: {address}')
    
user_info('Jack', 17, 'US')

#关键字参数，带上参数名称，那么顺序就无要求，可以乱序
user_info(age = 17, name = 'Tom', address = 'Northport')

#缺省参数，即定义函数时已经默认参数值，后续不传参，则默认为默认值，同时缺省参数需要放到参数最后
def user_info(name, age, address = 'Duke'):
    print(f'name {name} age {age} address {address}')
    
# *args:只能接收所有的位置参数(会将参数打包成tuple)； *kwargs:只能接收所有的关键字参数(会将所有传入参数打包成字典); 同时如果存在多种类型参数，顺序：*args, 缺省参数，*kwargs
def method04(*args, age = 17, *kwargs):
    print(f'args: {args}')
    print(f'kwargs.name: {kwargs.get('name')}')
```

### 拆包和组包

```python
#组包，多个参数放到一个容器中
list = [11, 22, 33, 44]

tuple = (11, 22, 33, 44)

dict = {name : Tom, age : 17, address: AL}

#拆包，一个容器中的值分拆到多个变量
a, b, c, d = list

x, y, z = tuple

name, age, address = dict #字典拆包只能得到键的值
```

### 引用详解

- 引用指的是地址值，即：变量在内存中的位置（地址）

- id(变量名)： 可以查看内存中的地址

- python中只有引用传递，即把地址拷贝/赋值过去

- 区分可变和不可变类型，可变类型（list, dict, set）在不改变地址的情况下可以修改变量内容；不可变(tuple, str, int, float, bool)是改变地址，修改变量值

  ```python
  a =10
  b = a
  c = a
  #使用id()查看内存地址
  id(a)
  id(b)
  id(c)
  
  #可变类型
  list = [1, 2, 3]
  id(list)
  list.append(4)
  id(list)
  
  #不可变类型
  a = 'abc'
  id(a)
  a = 'cde'
  id(a)
  ```

### 匿名函数

- 定义：没有名字的函数就叫匿名函数
- 格式：变量名 = lambda 形参列表 ： 函数体(只能写一行代码，且该代码的结果会被自动返回)
- 仅适用于简单业务场景，即函数体只有一行代码，且不需要函数名，避免了记忆

```python
my_getsum = lambda a, b : a + b

def my_func(a, b, fn)
	fn(a, b)
my_func(10, 20, lambda a, b : a + b)
```

### 函数的嵌套

- 一个函数中调用另一个函数
