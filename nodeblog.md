# node-blog-
学习用nodeJs创建简单的博客

##启动项目

###1.首先启动mongodb
	
	在命令行进入mongodb所在目录，C:\Program Files\MongoDB\Server\3.4\bin
	
	运行命令
	
	mongod --dbpath (项目所在目录，此处为C:\Users\Administrator\git\nodeblog\db) --port 27017
	
### 2.打开mongodb客户端，连接mongodb
### 3.进入项目所在目录，
	 node app.js
	 
### 4.打开浏览器
		
	localhost：8081（具体端口查看app.js 里面的设置）