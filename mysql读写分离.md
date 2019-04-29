# MySQL高可用架构

## 准备

- 两台Linux服务器(本说明基于Ubuntu16.04)
- 安装MySQL相同版本

## 主从复制

第一步

``` bash
# master: 外网ip: 47.98.54.86 内网ip: 172.16.81.2
vi /etc/mysql/mysql.conf.d/mysqld.cnf
#需要备份的数据库
# binlog-do-db=bytedesk
#不需要备份的数据库
# binlog-ignore-db=mysql
# 开启二进制日志功能，可以随便取，最好有含义（关键就是这里了）
log-bin=mysql-bin
# 设置server_id，一般设置为IP,注意要唯一
server_id=1
# 重启Mysqld服务
service mysqld restart
# 进入命令console
mysql -u root -p
# 创建数据同步用户，并赋予权限
CREATE USER 'bytedesk'@'%' IDENTIFIED BY 'password';
GRANT REPLICATION SLAVE ON *.* TO 'bytedesk'@'%';
```

第二步

``` bash
# slave: 外网ip: 47.99.38.99, 内网ip: 172.16.81.1
vi /etc/mysql/mysql.conf.d/mysqld.cnf
# 设置server_id，一般设置为IP,注意要唯一
server_id=2
# 重启
service mysqld restart
```

第三步

``` bash
# 登录 master console
mysql -u root -p
# 查看状态
mysql> show master status;
```

第四步

``` bash
# 登录 slave console
mysql -u root -p
# 根据第三步中的信息，修改下面命令
mysql> change master to master_host='172.16.81.2', master_user='bytedesk', master_password='password', master_port=3306, master_log_file='mysql-bin.000001', master_log_pos=0, master_connect_retry=30;
#
mysql> start slave;
#
mysql> show slave status\G;
```

第五步

``` bash
# 测试

```

常用命令

``` bash
# 查看主服务器的运行状态
mysql> show master status;
# 查看从服务器主机列表
mysql> show slave hosts;
# 获取binlog文件列表
mysql> show binary logs;
# 只查看第一个binlog文件的内容
mysql> show binlog events;
# 查看指定binlog文件的内容
mysql> show binlog events in 'mysql-bin.000001';
# 启动从库复制线程
mysql> START SLAVE;
# 停止从库复制线程
mysql> STOP SLAVE;
```

## 读写分离

``` bash
```
