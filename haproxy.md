# HAProxy

## 安装

- [下载](http://www.haproxy.org/#down)

``` bash
tar -xzvf haproxy-1.9.7.tar.gz
cd haproxy-1.9.7/
# 查看系统内核版本号
uname -r
mkdir -p /usr/local/haprpxy
make TARGET=generic ARCH=x86_64 PREFIX=/usr/local/haprpxy
make install PREFIX=/usr/local/haprpxy
# 安装成功后，查看haproxy版本
./usr/local/haprpxy/haproxy -v
```

```bash
# 添加haproxy组
groupadd haproxy
# 创建nginx运行账户haproxy并加入到haproxy组，不允许haproxy
# useradd -g haproxy haproxy -s /sbin/nologin
useradd -g haproxy haproxy -s /bin/false
```

## 配置

创建 && 编辑配置文件

``` bash
vi /usr/local/haprpxy/conf/haproxy.cfg
```

配置文件内容

``` bash
# 全局配置
global
  #日志输出配置，所有日志都记录在本机，通过local0输出
  log 127.0.0.1 local0 info
  #最大连接数
  maxconn 4096
  #改变当前的工作目录
  chroot /usr/local/haprpxy
  #以守护进程方式运行haproxy #debug #quiet
  daemon
  #debug
  #当前进程pid文件
  pidfile /usr/local/haprpxy/conf/haproxy.pid
  user haproxy
  group haproxy

#默认配置
defaults
  #应用全局的日志配置
  log global
  #默认的模式mode{tcp|http|health}
  #tcp是4层，http是7层，health只返回OK
  mode tcp
  #日志类别tcplog
  option tcplog
  #不记录健康检查日志信息
  option dontlognull
  #3次失败则认为服务不可用
  retries 3
  #每个进程可用的最大连接数
  maxconn 2000
  #连接超时
  timeout connect 5s
  #客户端超时
  timeout client 120s
  #服务端超时
  timeout server 120s

#绑定配置 rabbitmq amqp协议
listen rabbitmq_cluster 5672
  #配置TCP模式
  mode tcp
  #简单的轮询
  balance roundrobin
  #RabbitMQ集群节点配置
  # server <name>：定义RabbitMQ服务的内部标示，注意这里的“rmq_node”是指包含有含义的字符串名称，不是指RabbitMQ的节点名称。
  # <ip>:<port>：定义RabbitMQ服务的连接的IP地址和端口号。
  # check inter <value>：定义了每隔多少毫秒检查RabbitMQ服务是否可用。
  # rise <value>：定义了RabbitMQ服务在发生故障之后，需要多少次健康检查才能被再次确认可用。
  # fall <value>：定义需要经历多少次失败的健康检查之后，HAProxy才会停止使用此RabbitMQ服务。
  # weight <value>：定义了当前RabbitMQ服务的权重。
  server rmq_node1 192.168.0.1:5672 check inter 5000 rise 2 fall 3 weight 1
  server rmq_node2 192.168.0.2:5672 check inter 5000 rise 2 fall 3 weight 1
  server rmq_node3 192.168.0.3:5672 check inter 5000 rise 2 fall 3 weight 1

#绑定配置rabbitmq mqtt协议
listen rabbitmq_cluster 1883
  #配置TCP模式
  mode tcp
  #简单的轮询
  balance roundrobin
  #RabbitMQ集群节点配置
  # server <name>：定义RabbitMQ服务的内部标示，注意这里的“rmq_node”是指包含有含义的字符串名称，不是指RabbitMQ的节点名称。
  # <ip>:<port>：定义RabbitMQ服务的连接的IP地址和端口号。
  # check inter <value>：定义了每隔多少毫秒检查RabbitMQ服务是否可用。
  # rise <value>：定义了RabbitMQ服务在发生故障之后，需要多少次健康检查才能被再次确认可用。
  # fall <value>：定义需要经历多少次失败的健康检查之后，HAProxy才会停止使用此RabbitMQ服务。
  # weight <value>：定义了当前RabbitMQ服务的权重。
  server rmq_node1 192.168.0.1:1883 check inter 5000 rise 2 fall 3 weight 1
  server rmq_node2 192.168.0.2:1883 check inter 5000 rise 2 fall 3 weight 1
  server rmq_node3 192.168.0.3:1883 check inter 5000 rise 2 fall 3 weight 1

#绑定配置rabbitmq管理后台
listen rabbitmq_cluster 15672
  #配置TCP模式
  mode tcp
  #简单的轮询
  balance roundrobin
  #RabbitMQ集群节点配置
  # server <name>：定义RabbitMQ服务的内部标示，注意这里的“rmq_node”是指包含有含义的字符串名称，不是指RabbitMQ的节点名称。
  # <ip>:<port>：定义RabbitMQ服务的连接的IP地址和端口号。
  # check inter <value>：定义了每隔多少毫秒检查RabbitMQ服务是否可用。
  # rise <value>：定义了RabbitMQ服务在发生故障之后，需要多少次健康检查才能被再次确认可用。
  # fall <value>：定义需要经历多少次失败的健康检查之后，HAProxy才会停止使用此RabbitMQ服务。
  # weight <value>：定义了当前RabbitMQ服务的权重。
  server rmq_node1 192.168.0.1:15672 check inter 5000 rise 2 fall 3 weight 1
  server rmq_node2 192.168.0.2:15672 check inter 5000 rise 2 fall 3 weight 1
  server rmq_node3 192.168.0.3:15672 check inter 5000 rise 2 fall 3 weight 1

#haproxy监控页面地址
listen monitor :8100
  mode http
  option httplog
  # maxconn 10
  # timeout client 100s
  # timeout server 100s
  # timeout connect 100s
  # timeout queue 100s
  stats enable
  stats uri /stats
  stats refresh 5s
  # stats hide-version
  # stats show-node
  # stats auth admin:password
  # stats uri /haproxy?stats
```

```bash
# 启动
./usr/local/haproxy/sbin/haproxy -f /usr/local/haproxy/conf/haproxy.cfg
# 浏览器打开，其中ip为服务器地址
http://ip:8100/stats
```

## 高可用

## 参考

- [HAProxy](http://www.haproxy.org/)
