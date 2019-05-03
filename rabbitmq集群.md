# rabbitmq集群

RabbitMQ Cluster是根据Erlang的实现的。必须满足一下几个要求：

- 所有机器上，必须Erlang运行时和RabbitMQ的版本相同。（否则会不能连接到一起）
- 所有机器上，的Erlang的Cookie都相同。

``` bash
# 集群中所有机器的/etc/hosts文件中必须同时包含集群中所有机器 ip hostname
# 同步hosts
vi /etc/hosts
192.168.0.1 mq-01
192.168.0.2 mq-02
192.168.0.3 mq-03
```

``` bash
# 将任意一台服务器的~/.erlang.cookie文件同步到其他所有服务器（所有服务器必须一致，文件内容相同）
# 同步.erlang.cookie
```

``` bash
# 192.168.0.1
./bin/rabbitmq-server -detached #让当前rabbitmq-server的进程后台运行。
./bin/rabbitmqctl cluster_status          #获得集群配置信息。
```

``` bash
# 192.168.0.2 && 192.168.0.3
./bin/rabbitmqctl stop_app  #停止rabbitmq运行
./bin/rabbitmqctl join_cluster --ram rabbit@mq-01  #加入到rabbit节点中，使用内存模式。
./bin/rabbitmqctl cluster_status  #查看状态
./bin/rabbitmqctl start_app  #启动rabbitmq
./bin/rabbitmqctl cluster_status  #查看状态
```

``` bash
```

``` bash
```

## 参考

- [Distributed RabbitMQ brokers](https://www.rabbitmq.com/distributed.html)
- [Clustering Guide](https://www.rabbitmq.com/clustering.html)
- [Highly Available (Mirrored) Queues](https://www.rabbitmq.com/ha.html)
- [HAProxy](http://www.haproxy.org/)
- [KeepAlived](https://www.keepalived.org/)
- [用 HAproxy 搭建 RabbitMQ 集群](https://www.cnblogs.com/tiantiandas/p/rabbitmq_haproxy.html)
- [基于 Keepalived + HAproxy 的 RabbitMQ 高可用配置实践](https://hoxis.github.io/keepalived-haproxy-rabbitmq.html)
