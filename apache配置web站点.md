# apache配置web站点

## 以tfs为例

**tfs的IP为166.111.69.50**

1、安装httpd及测试工具

    yum install httpd -y

    yum install elinks  -y

    yum install httpd-devel -y

2、查看配置信息

    vim /etc/httpd/conf/httpd.conf

1）apache服务器的外部相关配置内容

    ServerRoot "/etc/httpd"  #apache配置文件的根目录

    Timeout 60  #超时时间，即连接服务端在60秒内没有任何操作，即自动断开

    Listen 80   #监听的端口

    ServerAdmin root@localhost  #设置管理员，e-mail 地址

    ServerName www.example.com:80  #服务器主机名.

2）apache服务器的主配置内容

    DocumentRoot "/var/www/html"   #网站页面根目录,存放文档的地方

<Directory "/var/www/html"> 

Options Indexes FollowSymLinks #O目录浏览 #Followsymlinks:可以用连接，要是想要禁止显示文件目录，可以直接在‘indexes’前加‘-’。

    AllowOverride None

    Order allow,deny #目录与访问的控制

    Allow from all 

</Directory>

3、启动服务

    service httpd start

一次启动Apache serve

    chkconfig httpd on

设置Apache serve 随开机启动

成功启动Apache，本例监听端口为8080，在浏览器输,166.111.69.50:8080，可以看到Apache的默认主页，把默认主页替换为自己的项目主页

1、取消apache默认欢迎页：它会显示目录，列表，图标

    vim /etc/httpd/conf.d/welcome.conf

#<LocationMatch "^/+$">   #把红色内容注释

#    Options -Indexes

#    ErrorDocument 403 /error/noindex.html

#</LocationMatch>

此时重启服务，service httpd restart

会看到默认主页显示的是默认目录，把项目代码放在/var/www/html目录下，首页命名为index。

重启服务，打开166.111.69.50:8080

看到项目。完成。

**tips:**如果在过程中遇到端口被占用的情况，1可以查看端口的pid，kill pid

2可以在配置文件中更换listen的端口号


