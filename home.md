# 萝卜丝·服务器部署说明

## 架构图

![部署架构图](./img/structure.png)

## 准备

- [Nginx](https://github.com/Bytedesk/bytedesk-server/wiki/nginx)
- [MySQL](https://github.com/Bytedesk/bytedesk-server/wiki/mysql)
- [Redis](https://github.com/Bytedesk/bytedesk-server/wiki/redis)
- [RabbitMQ](https://github.com/Bytedesk/bytedesk-server/wiki/rabbitmq)
- [Zookeeper](https://github.com/Bytedesk/bytedesk-server/wiki/zookeeper)

## 配置


### 服务器端

- [下载](https://github.com/Bytedesk/bytedesk-server/releases/download/v2.1.5-alpha/2.1.5-SNAPSHOT.zip)
- 解压
- 修改配置config/application.properties

- MySQL

``` bash
# mysql 5.7
#spring.datasource.driver-class-name=com.mysql.jdbc.Driver
spring.datasource.url=jdbc:mysql://127.0.0.1:3306/bytedesk?autoReconnect=true&characterEncoding=utf8&useSSL=true
spring.datasource.username=root
spring.datasource.password=
```

- Redis

``` bash
# redis缓存
spring.cache.type=Redis
spring.redis.database=0
# Redis服务器地址
spring.redis.host=127.0.0.1
# Redis服务器连接端口
spring.redis.port=6379
# Redis服务器连接密码（默认为空）
spring.redis.password=
```

- 上传文件

``` bash
# 腾讯云cos
upload.type=tencent
# 创建bucket并需要在此bucket下创建文件夹：apns/development(二级文件夹), apns/production(二级文件夹), avatars, images, voices, files
# 存储桶所属地域
tencent.bucket.location=ap-shanghai
# 存储桶名称
tencent.bucket.name=bytedesk-1251020864
# 访问域名
tencent.bucket.domain=https://bytedesk-1251020864.cos.ap-shanghai.myqcloud.com

#API密钥管理获取
tencent.appid=
tencent.secretid=
tencent.secretkey=
```

- RabbitMQ

``` bash
spring.rabbitmq.host=127.0.0.1
spring.rabbitmq.port=5672
spring.rabbitmq.username=用户名
spring.rabbitmq.password=密码
spring.rabbitmq.stomp.port=61613
spring.rabbitmq.stomp.login=stomp_web
spring.rabbitmq.stomp.passcode=stomp_web
```

- ZooKeeper

``` bash
zk.url=ip:port
```

### 安卓端

### iOS端

### web端

## 其他

- [网址](https://github.com/Bytedesk/bytedesk-server/wiki)