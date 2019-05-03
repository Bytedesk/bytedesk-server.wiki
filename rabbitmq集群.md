# rabbitmq集群

``` bash
# 同步hosts
vi /etc/hosts
192.168.0.1 mq-01
192.168.0.2 mq-02
192.168.0.3 mq-03
```

``` bash
# 同步.erlang.cookie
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
