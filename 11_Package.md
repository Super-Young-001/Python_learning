## 包 Package

**概念**：python中模块指的是Module，一个 .py文件 = 1个模块

```python
# 模块的导入方式
# 方式1 
import 模块名   #后续通过模块名.函数名() 的方式调用
#方式2
import 模块名 as 别名   #后续通过别名.函数名()的方式调用
#方式3
from 模块名 import 函数名   #后续通过函数名()的方式直接调用
#方式4
from 模块名 import 函数名 as 别名  #后续通过别名()的方式直接调用
#方式5
from 模块名 import *  #后续通过函数名()的方式直接调用

#方法1
import time
time.sleep(2)
time.localtime()
time.time()

#方法2
import time as t
t.sleep(2)
t.localtime()
t.time()

#方法3
from time import sleep, localtime
sleep(2)
localtime()
time()

#方法4
from time import sleep as sl, localtime as lt
sl(2)
lt()

#方法5
from time import *
sleep(2)
localtime()
time()
```

### 调试调用自定义模块

**结构**

```json
my_package
	__init__.py
	my_module01.py
	my_module02.py
```

**my_module01.py**

```python
# 自定义模块
#__all__属性针对from test.py import * 这种方式有用，只会导入指定的函数，其他函数不可用
__all__ = ['func01', 'func02']
 def getSum(a, b):
        print(__name__)
        return a + b
    
 def func01():
    print('function 01')
    
 def func02():
    print('function 02')
    
#这里__name__ = '__main__'每个函数都有，当只运行当前程序时，该函数运行；当当前模块被调用时，这一段不会运行
 if __name__ = '__main__'
	print(getSum(11, 22))
```

**test**

```python
# import另一个package的时候，会执行被导入的程序，除了__name__这里，同时后创建函数实例
# 如果导入的多个模块中，有同名函数，默认会使用最后导入的某块的函数
import test as t
t.func01()
t.func02()
t.getSum(10, 20)

#导包方式
import 包名.模块名  # 通过包名.模块名.函数名()方式调用
from 包名 import 模块名  # 通过模块名.函数名()的方式调用
```

**init.py**

```python
# init文件
# import package的时候，init文件就一定会执行
# __all__ 定义的函数，只在 from my_package import * 的时候才会起作用，表明只会加载这两个模块
__all__ = ['my_module01', 'my_module02']

#init还有一个好处是可以简化函数调用书写
from .module01 import func01
from .module02 import func02

#后续在test中调用可以简化书写，包名.函数名()
my_package.func01()
my_package.func02()
```
### OS模块

- 全称是Operating System，系统模块，是用来操作文件夹，文件，路径等
- 属于第三方包，使用时候需要导包

```python
常用函数
getcwd() # get current work directory
chdir() # change directory
mkdir() # make directory
rmdir() # remove directory
rename() # 改名
listdir()  # 获取指定目录下，所有子级文件或者文件夹

import os
os.getcwd
os.chdir("d:/") 
os.mkdir('aa') #创建文件夹
os.rmdir('aa') #删除文件夹
os.rename('1.txt', '2.txt') #改名
os.listdir('./')  #只是列出当前目录下所有子级文件或者文件夹(不包括子级的子级)
os.listdir('d:/') 
```


