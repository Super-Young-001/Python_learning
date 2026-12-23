## 文件操作

### 读

```python
#打开文件
f = open('文件路径', '打开模式', 码表)
#python中的路径三种表达方式 
	# 1. \\ 
	# 2. / 
	# 3. r'\'
f = open('./data/a.txt', 'r')
f = open('./data/a.txt', 'rb') #以二进制形式来读
    
#读取文件
f.read(num)  #一次读取num个字节的数据，不写一次性读取所有数据
f.readline() #一次读取一行
f.readlines()  #一次性读取所有行，且会把每行数据封装到一个列表

#关闭文件
文件对象名.close()
```

### 写

```python
f = open('./data/b.txt', 'w')
f = open('./data/b.txt', 'a')

f.write('hello good study!\n')
f.close()

#案例-备份文件
```

```python
# with open 语法
with open('路径', '模式', '码表') as 别名, open ('路径', '模式', 码表) as 别名:
    语句体
    
with open('.\data\a.txt', 'rw') as src, open('.\data\b.txt', 'w') as tgt:
    while True:
    	data = src.readline()
        data = src.read(1024*8)
        if len(data) <= 0
        	break
    	tgt.write(data)
```



