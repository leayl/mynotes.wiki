## 一、下载Apache24后，报不支持TLSv1.3的错误
则打开“Apache24\conf\extra\httpd-ahssl.conf”文件，找到  
“\#\<IfDefine ENABLE_TLS13>  
  \#  SSLProtocol -all +TLSv1.2 +TLSv1.3  
”，删除后面的“+TLSv1.3"。
## 二、配置Django服务
### 1. 配置SRVROOT
找到:"Define SRVROOT"，将Apache服务目录加到后面，如:“Define SRVROOT "D:/Apache24"”
### 2.配置监听
找到“#Listen 12.34.56.78:80”，将后面的修改成自己的，如：  
“\
#Listen 12.34.56.78:80  
Listen 10.62.50.111:8000  
”
### 3.配置ServerName
找到“ServerName”，如果没有DNS，则填写IP地址，如“ServerName 10.62.50.111:8000”。
### 4.配置wsgi模块信息(这里开始的内容都是新增的，不是修改原来的内容)
安装好python的wsgi模块后，出来的三行字符复制过来，如：  
LoadFile "C:/Users/ywx616692/AppData/Local/Programs/Python/Python37/python37.dll"  
LoadModule wsgi_module "d:/envs/python_django/lib/site-packages/mod_wsgi/server/mod_wsgi.cp37-win_amd64.pyd"  
WSGIPythonHome "d:/envs/python_django"
### 5.设置工程中的wsgi路径
再设置工程中的wsgi路径，如：  
WSGIScriptAlias / D:\project\5GCIDManageSystem\LibProcessCoustruction\wsgi.py
### 6.设置工程路径
设置工程的路径：  
WSGIPythonPath D:\project\5GCIDManageSystem
### 7.设置wsgi路径
\<Directory D:\project\5GCIDManageSystem\LibProcessCoustruction>  
    \<Files wsgi.py>  
        Require all granted  
    \</Files>  
\</Directory>
### 8.设置静态文件路径
Alias /static D:\project\5GCIDManageSystem\static  
\<Directory D:\project\5GCIDManageSystem\static>  
    AllowOverride None    
    Options None    
    Require all granted    
\</Directory>  
ohmygod

