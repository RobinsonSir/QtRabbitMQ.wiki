Welcome to the QtRabbitMQ wiki!


### RabbitMQ简介
  MQ全称为Message Queue, 消息队列（MQ）是一种应用程序对应用程序的通信方法。RabbitMQ简单理解，可以将它比喻为邮局，人们给邮局投递信件，邮局将信件派送给收件人。
  
具体工作原理大家参考RabbitMQ官网：
http://www.rabbitmq.com/

### Qt环境
(1)，Qt5.3.1，系统win7   
(2)，RabbitMQ server(官网下载安装：http://www.rabbitmq.com/download.html)

本文实现的为RabbitMQ 客户端，首先需要自行安装RabbitMQ server。

此客户端使用的RabbitMQ的Routing模式（type=direct），参考官网：
http://www.rabbitmq.com/getstarted.html

![RabbitMQ Routing](http://img.blog.csdn.net/20170828224433105?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvemJjNDE1NzY2MzMx/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)

程序截图。
![Client1](http://img.blog.csdn.net/20170828223515217?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvemJjNDE1NzY2MzMx/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)

![Client2](http://img.blog.csdn.net/20170828223532465?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvemJjNDE1NzY2MzMx/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)

说明：
(1)，serverIP 为RabbitMQ server 的ip, port默认为5672  
(2)，connect之后 两个客户端就可以互发信息了。

本文代码参考：https://github.com/RobinsonSir/qamqp

CSDN: http://blog.csdn.net/zbc415766331/article/details/77659204