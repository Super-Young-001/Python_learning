## 字符串

- 单引号，双引号，三引号均可表达字符串
- 字符串可以乘上一个整数: 字符串 * num



### 字符串的输入输出

输入：

```python
input("please input a string:")
```

输出： 

```python
print(f"your name is {name}") 
print("your name is %s" % name)
```

两种方式表达，用f更简单也更常见

### 下标

```python
my_str = "hello python"

my_str[0]

my_str[-1]

len(my_str)

my_str[len(my_str)-1]
```

### 切片

```python
my_str[2:4:1] #带步长

my_str[2:4]

my_str[:3] #从初始位置

my_str[2:] #初始位置从2开始

my_str[-4: -1] #倒序截取，仍然是取左不取右 [ )

my_str[ : : -1] #整个字符串倒序
```

### 查找

- 方法一：find() & rfind()

```python
my_str.find('hello')

my_str.find(sub_str, start, end) 

my_str.rfind('itcast') #从右边开始找，找到第一个就结束，仍然从左边0开始计数
```

- 方法二：index & rindex

```python
my_str.index('hello')

my_str.rindex('hello') #从右边开始找，找到第一个就停止，计数仍然从左边0开始计数
```

- count()   #统计发生的次数

```python
my_str.count('aaaa')

count(str, start, end)
```

### 字符串替换方法 replace()

```python
my_str.replace(old_str, new_str, count)    # count:替换次数
```

### 字符串分割 split()

```python
my_str.split(sub_str, count)

#sub_str：默认是全部切割

#count：切割次数
my_str.rsplit(sub_str, count) #从右切割
```

### 字符串连接join()

```python
my_str = '_'.join('hello') #h_e_l_l_o

my_list = ['my', 'first', 'python', 'code']
print("_".join(my_list))  #my_first_python_code
```

