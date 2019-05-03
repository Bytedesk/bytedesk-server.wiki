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

``` bash
# 可选部分，可忽略
# 加为系统服务
# chkconfig –-add keepalived
# 开机启动
# chkconfig keepalived on
# 查看开机启动的服务
# chkconfig –list
# 启动、关闭、重启
# service keepalived start|stop|restart
#
# ubuntu: chkconfig: command not found 解决方案：
# ubuntu中chkconfig已经被sysv-rc-conf替代，具体如下操作如下
# sudo apt install sysv-rc-conf
# sudo cp /usr/sbin/sysv-rc-conf /usr/sbin/chkconfig
# sysv-rc-conf keepalived on
```

## 配置

一个功能比较完整的常用的keepalived配置文件，主要包含三块：全局定义块、VRRP实例定义块和虚拟服务器定义块。全局定义块是必须的，如果keepalived只用来做HA，虚拟服务器是可选的。

``` bash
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
  lvs_id string
  # 标识本节点的字条串,通常为hostname
  router_id string
}

#VRRP 实例定义块
vrrp_sync_group string {
  group {
    string
    string
  }
}

vrrp_instance string {
  # 实例状态，只有MASTER 和 BACKUP两种状态，并且需要全部大写
  state MASTER|BACKUP
  virtual_router_id num
  # 对外提供服务的网卡接口，即VIP绑定的网卡接口
  interface string
  # 本机IP地址
  mcast_src_ip @IP
  priority num
  advert_int num
  nopreempt
  smtp_alert
  lvs_sync_daemon_interface string
  authentication {
      auth_type PASS|AH
      auth_pass string
  }

  virtual_ipaddress {  # Block limited to 20 IP addresses @IP
      @IP
      @IP
  }
}

#虚拟服务器定义块
virtual_server (@IP PORT)|(fwmark num) {
  delay_loop num
  lb_algo rr|wrr|lc|wlc|sh|dh|lblc
  lb_kind NAT|DR|TUN
  persistence_timeout num
  protocol TCP|UDP
  real_server @IP PORT {
    weight num
    notify_down /path/script.sh
    TCP_CHECK {
        connect_port num
        connect_timeout num
    }
  }

  real_server @IP PORT {
    weight num
    MISC_CHECK {
        misc_path /path_to_script/script.sh(or misc_path “/path_to_script/script.sh <arg_list>”)
    }
  }

  real_server @IP PORT {
    weight num
    HTTP_GET|SSL_GET {
      url {
          # You can add multiple url block path alphanum
          digest alphanum
      }
      connect_port num
      connect_timeout num
      nb_get_retry num
      delay_before_retry num
    }
  }
}
```

``` bash
```

``` bash
```

## 参考

- [KeepAlived](https://www.keepalived.org/)
