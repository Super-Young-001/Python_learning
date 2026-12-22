## IF 判断语句

```python
if 判断条件：

	判断条件为True，会执行的代码
```



## IF ELSE 语句

```python
if 判断条件:

	判断条件为true时，会执行的代码
else:

	判断条件为False时，会执行的代码
```



## IF ELIF 语句

```python
if 判断条件1:

​	判断条件1成立，执行

elif 判断条件2:

​	判断条件2成立，执行

else:

​	判断条件1和2都不成立，执行
```

- Import random
- num = random.randint(a, b)   //产生[a,b]之间的随机整数

### 三目运算

```python
表达式 1 if 判断条件 else 表达式 2
```



## while 循环

```
while 判断条件：

	条件成立，执行代码
```

while 和 if 的区别，while 条件成立，会一直执行；if 条件成立，只会执行一次



## 循环嵌套

```python
while 判断条件1：

​	代码1

​	while 判断条件2：

​		代码2
```



## for 循环

```python
for 变量 in 字符串：

​	代码
```

- range(5)  //[0, 5)
- range(3, 7)  //[3, 7)
- range(1, 10, 3)  //3是步长

```python
for i in 'hello':

for i in range(5):

for i in range(3, 7):

for i in range(1, 10, 3):
```



## Break and Continue

continue 是结束当前循环，继续下一次；Break是中断整个循环

Break 和 Continue只能用在循环中

```python
for i in "Hello Python":

​	if i == 'P':

​		print("contain P")

​		break

else:  //此处else只有当不是break中断循环的时候才会执行，也就是说循环被break中断，是不会执行这里的else的

​	print("not contain P") 
```

- 个位数：num % 10
- 十位数：num // 10
