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
- return返回多个数据值，默认是以元组的形式进行返回的

```python
result = func(10, 20)
print(result[0], result[1])
```

### 函数的嵌套

- 一个函数中调用另一个函数
