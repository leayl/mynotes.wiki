### 1.格式
os.walk(top, topdown=True, οnerrοr=None, followlinks=False)
  top:目标路径   
  topdown:递归方式，默认True，从目标路径开始往下，False则从目标路径子目录网上到目标路径   
    
返回元祖tupple(dirpath, dirnames, filenames)   
  dirpath 是一个string，代表目录的路径，   
  dirnames 是一个list，包含了dirpath下所有子目录的名字。   
  filenames 是一个list，包含了非目录文件的名字。   

### 2.例子（获取某文件夹大小，单位为字节B）
```
import os   

size = 0   
for root, dirs, files in os.walk('D:\mydir'):  
    # 获取目录下所有文件大小并累计求和
    size += sum([os.path.getsize(os.path.join(root, file)) for file in files])   

print(size)
```