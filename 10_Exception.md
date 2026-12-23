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

