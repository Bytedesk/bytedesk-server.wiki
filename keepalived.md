# KeepAlived

## 安装

- [下载](https://www.keepalived.org/download.html)

``` bash
tar -zxvf keepalived-2.0.15.tar.gz
cd keepalived-2.0.15
mkdir -p /usr/local/keepalived
./configure --prefix=/usr/local/keepalived
make && make install
```

``` bash
# keepalived启动脚本变量引用文件，默认文件路径是/etc/sysconfig/，也可以不做软链接，直接修改启动脚本中文件路径即可（安装目录下）
mkdir /etc/sysconfig
cp /usr/local/keepalived/etc/sysconfig/keepalived  /etc/sysconfig/keepalived
# 将keepalived主程序加入到环境变量（安装目录下）
cp /usr/local/keepalived/sbin/keepalived /usr/sbin/keepalived
# keepalived启动脚本（源码目录下），放到/etc/init.d/目录下就可以使用service命令便捷调用
cp /usr/local/keepalived/sbin/keepalived  /etc/init.d/keepalived
# 将配置文件放到默认路径下
mkdir /etc/keepalived
cp /usr/local/keepalived/etc/keepalived/keepalived.conf /etc/keepalived/keepalived.conf
```

## 配置

一个功能比较完整的常用的keepalived配置文件，主要包含三块：全局定义块、VRRP实例定义块和虚拟服务器定义块。全局定义块是必须的，如果keepalived只用来做HA，虚拟服务器是可选的。

``` bash
! Configuration File for keepalived
#全局定义块
global_defs {
  # 用于服务有故障时发送邮件报警，可选项，不建议用. 需要系统开启sendmail服务，建议用第三独立监控服务，如用nagios全面监控代替
  # notification_email {
  #   270580156@qq.com
  #   2939499399@qq.com
  # }
  # notification_email_from bytedesk@163.com
  # smtp_server smtp.163.com
  # smtp_connect_timeout 10000
  # lvs负载均衡器标识，在一个网络内，它的值应该是唯一的
  # lvs_id string
  # 标识本节点的字条串,通常为hostname
  # 此为主服务器配置，从服务器上面需要修改为 BYTEDESK_SLAVE 或其他
  router_id BYTEDESK_MASTER
  # vrrp_skip_check_adv_addr
  # vrrp_strict
  # vrrp_garp_interval 0
  # vrrp_gna_interval 0
}

#Haproxy服务启动, 监测haproxy进程状态，健康检查，每2秒执行一次
vrrp_script chk_haproxy {
  #监控haproxy进程的脚本, 根据自己的实际路径放置
  script "/etc/keepalived/check_haproxy.sh"
  #每两秒进行一次
  interval 2
  #如果script中的指令执行失败，vrrp_instance的优先级会减少4个点
  weight -4
}

vrrp_instance VI_1 {
  # 实例状态，只有MASTER 和 BACKUP两种状态，并且需要全部大写
  #主机为MASTER，备机为BACKUP
  state MASTER
  #主备机必须相同
  #取值在0-255之间，用来区分多个instance的VRRP组播，同一网段中virtual_router_id的值不能重复，否则会出错。
  virtual_router_id 51
  # 对外提供服务的网卡接口，即VIP绑定的网卡接口
  # 监测网络端口，用ipconfig查看, 服务器固有IP（非VIP）的网卡
  interface eth0
  # 本机IP地址, MASTER服务器IP,从服务器写从服务器的IP
  # mcast_src_ip @IP
  # 节点优先级，取值范围0～254，MASTER要比BACKUP高
  #主备机取不同的优先级，主机要大。从服务器上改为50
  #用来选举master的，要成为master，那么这个选项的值最好高于其他机器50个点。此时，从服务器要低于100；
  priority 100
  #VRRP Multicast广播周期秒数
  # MASTER与BACKUP节点间同步检查的时间间隔，单位为秒
  advert_int 1
  # 禁止抢占服务
  # nopreempt
  # 有故障时是否激活邮件通知
  # smtp_alert
  # lvs_sync_daemon_interface string
  #认证区域
  authentication {
    #VRRP认证方式, 推荐使用PASS（密码只识别前8位）
    auth_type PASS
    #VRRP口令 主备机密码必须相同
    auth_pass 12345678
  }
  #调用haproxy进程检测脚本
  track_script {
    chk_haproxy
  }
   #VIP 漂移地址 即集群IP地址, 可以设置多个
  virtual_ipaddress {
    47.98.54.86
  }
}

#VRRP 实例定义块
# vrrp_sync_group string {
#   group {
#     string
#     string
#   }
# }

#虚拟服务器定义块
# virtual_server 192.168.200.100 443 {
  # # 健康检查时间间隔，单位：秒
  # delay_loop 6
  # # 负载均衡调度算法，互联网应用常用方式为wlc或rr
  # # lb_algo rr|wrr|lc|wlc|sh|dh|lblc
  # lb_algo rr
  # # 负载均衡转发规则。包括DR、NAT、TUN 3种，一般使用路由（DR）转发规则
  # # lb_kind NAT|DR|TUN
  # lb_kind NAT
  # # http服务会话保持时间，单位：秒
  # persistence_timeout 30
  # # 转发协议，分为TCP和UDP两种
  # # protocol TCP|UDP
  # protocol TCP
  # # 真实服务器IP和端口，可以定义多个
  # real_server 192.168.200.4 1358 {
  #   # 负载权重，值越大，转发的优先级越高
  #   weight 1
  #   # 服务停止后执行的脚本
  #   # notify_down /path/script.sh
  #   # 服务有效性检测
  #   TCP_CHECK {
  #     # 服务连接端口
  #     connect_port num
  #     # 服务连接超时时长，单位：秒
  #     connect_timeout num
  #     # 服务连接失败重试次数
  #     # nb_get_retry
  #     # 重试连接间隔，单位：秒
  #     # delay_before_retry
  #   }
  # }

  # real_server 192.168.200.5 1358 {
  #   weight 1
  #   HTTP_GET {
  #     url {
  #       path /testurl/test.jsp
  #       digest 640205b7b0fc66c1ea91c463fac6334d
  #     }
  #     url {
  #       path /testurl2/test.jsp
  #       digest 640205b7b0fc66c1ea91c463fac6334d
  #     }
  #     url {
  #       path /testurl3/test.jsp
  #       digest 640205b7b0fc66c1ea91c463fac6334d
  #     }
  #     connect_timeout 3
  #     retry 3
  #     delay_before_retry 3
  #   }
  # }

  # real_server @IP PORT {
  #   weight num
  #   MISC_CHECK {
  #       misc_path /path_to_script/script.sh(or misc_path “/path_to_script/script.sh <arg_list>”)
  #   }
  # }

  # real_server @IP PORT {
  #   weight num
  #   HTTP_GET|SSL_GET {
  #     url {
  #         # You can add multiple url block path alphanum
  #         digest alphanum
  #     }
  #     connect_port num
  #     connect_timeout num
  #     nb_get_retry num
  #     delay_before_retry num
  #   }
  # }
# }
```

``` bash
# 编辑文件check_haproxy.sh
vi /etc/keepalived/check_haproxy.sh
```

``` bash
# check_haproxy.sh文件内容
#!/bin/bash
if [ $(ps -C haproxy --no-header | wc -l) -eq 0 ]; then
   /usr/local/haproxy/sbin/haproxy -f /usr/local/haproxy/conf/haproxy.cfg
   sleep 3

   if [ $(ps -C haproxy --no-header | wc -l) -eq 0 ]; then
          /etc/init.d/keepalived stop
   fi
fi
```

``` bash
# 此文件root组读写权限,并且允许程序执行此文件
chmod 777 /etc/keepalived/check_haproxy.sh
```

``` bash
# 查看keepalived状况
service keepalived status
# 启动、关闭、重启
service keepalived start
service keepalived stop
service keepalived restart
# 查看Keepalived生成的VIP是否与主服务器绑定
ip addr
# 停止
killall keepalived
```

``` bash
# 可选部分，可忽略
# 加为系统服务
# chkconfig –-add keepalived
# 开机启动
# chkconfig keepalived on
# 查看开机启动的服务
# chkconfig –list
#
# ubuntu: chkconfig: command not found 解决方案：
# ubuntu中chkconfig已经被sysv-rc-conf替代，具体如下操作如下
# sudo apt install sysv-rc-conf
# sudo cp /usr/sbin/sysv-rc-conf /usr/sbin/chkconfig
# sysv-rc-conf keepalived on
```

## 参考

- [KeepAlived](https://www.keepalived.org/)
- [Linux下Keepalived安装与配置](https://blog.csdn.net/bbwangj/article/details/80346428)
- [RabbitMQ负载均衡（3）——Keepalived+HAProxy实现高可用的负载均衡](https://blog.csdn.net/u013256816/article/details/77171017)
