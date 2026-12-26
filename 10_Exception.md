## 异常处理-try-except

- **Definition:** 在python中，我们把程序出现的所有的非正常情况，统称为异常，俗称 ‘Bug’。

- **常见的异常：**

  - FileNotFoundError

  - ZeroDivisionError

- **异常的默认处理方式**：程序会将异常打印到中控台，并终止程序的执行

```python
# 捕获异常：异常被捕获，程序会自动往下执行，不会中断。
# 格式：
try:
    possible bug code
except:
    possible solutions

# 格式1应用    
try:
    src_f = open('.\data\a.txt', 'r')
except:
    print('file not found, but we can continue')
    
# 格式2
try:
    src_f = open('b.txt', 'r')
    num = 10 // 0
except (NameError, FileNotFoundError) as e:
    print('something wrong with code')
    print(e)
    
# 格式3：通用格式。不论何种类型的异常，统一用Exception来表达
try:
    xxxxx
except Exception as e:
    print(e)
    
# 格式4：完整格式
try:
    执行代码
except Exception as e:
    print(f'{e}')
else:
    如果try不报错，执行的代码
finally：
	始终要执行的代码
```

### 异常的传递性

- 异常是具有传递性的，如果不处理，会传递给异常的调用者，逐级传递，直至这个异常被处理，或者传递到main还不处理，程序就会直接报错。

```python
def func1():
	return 10 // 0

def func2():
    func1()

def func3():
    func2()
    
if __name__ == '_main_':
    func3()
```
## 自定义管理器

```python
# 对于某段代码，可能执行会报异常，以下以打开文件举例
file = open(r'.\code\a.txt', 'r')
file.read()
file.close()

# 对于异常，我们可以用try...except...finally
try:
    file = open(r'.\code\a.txt', 'r')
    print(file.read())
except:
    print('something is wrong')
finally:
    file.close()
    
# 上述代码仍然可能出现问题，比如忘记释放资源，忘记file.close(), 又或者可读性很差
# 解决方案是用 with open() as ... 来规避
with open(r'.\code\a.txt', 'r', encoding = 'utf-8') as file:
    print(file.read())
```

```python
# 上述with...as...方法的具体实现如下
# 创建自定义类 MyFile
class MyFile(object):
    def __init__(self, file_name, file_mode):
        self.file_name = file_name
        self.file_mode = file_mode
        self.file = None
        
    def __enter__(self):
        self.file = open(self.name, self.mode)
        return self.file
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        self.file.close()
        print('released resources')
        
if __name__ = '__main__':
    with MyFile(r'\code\a.txt', 'r') as text
    	text.read()
        
# 使用with...as...的最大好处是在创建实例时，只会执行__init__函数和，__enter__函数，完成这个代码块后，才会自动执行__exit__函数，释放资源
# 这个写法就是帮助我们自动释放资源
```


