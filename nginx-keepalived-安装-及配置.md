一、安装之前首先确认系统中是否已安装gcc、openssl-devel、pcre-devel、zlib-devel
     #yum -y install gcc openssl-devel pcre-devel zlib-devel
     #yum -y install libtool
     #yum -y install gcc-c++
     yum -y install gcc automake autoconf libtool make

 


二、安装pcre-devel库（使Nginx支持http rewrite的模块）
      #tar zxvf pcre-8.31.tar.gz
      #cd pcre-8.31
      #./congigure
      #make
      #make install





三、安装Nginx
    #tar zxvf nginx-1.2.4.tar.gz
    #cd nginx-1.2.4
    #./configure --with-http_stub_status_module --with-http_gzip_static_module --prefix=/usr/local/ngnix/nginx-1.12.0
    #make
    #makeinstall

   注：--with-http_stub_status_module 可以用来启用Nginx的NginxStatus功能，以监控Nginx的当前状态。
       --with-http_gzip_static_module 支持在线实时压缩输出数据流。


#定义Nginx运行的用户和用户组
#user root root;
#nginx进程数，建议设置为等于CPU总核心数。
worker_processes 4;
#全局错误日志定义类型，[ debug | info | notice | warn | error | crit ]
error_log  logs/nginx.log info;
#进程文件
pid logs/nginx.pid;
#一个nginx进程打开的最多文件描述符数目，理论值应该是最多打开文件数（系统的值ulimit -n）与nginx进程数相除，但是nginx分配请求并不均匀，所以建议与ulimit -n的值保持一致。
worker_rlimit_nofile 1024;


#工作模式与连接数上限
events{ 
    #设置网路连接序列化，防止惊群现象发生，默认为on
    accept_mutex on;   
    #设置一个进程是否同时接受多个网络连接，默认为off 
    multi_accept on;  
    #参考事件模型，use [ kqueue | rtsig | epoll | /dev/poll | select | poll ]; epoll模型是Linux 2.6以上版本内核中的高性能网络I/O模型，如果跑在FreeBSD上面，就用kqueue模型。
    use epoll; 
    #单个进程最大连接数（最大连接数=连接数*进程数）
    worker_connections 1024;
}


#设定http服务器，利用它的反向代理功能提供负载均衡支持
http{
      include mime.types; #文件扩展名与文件类型映射表
      log_format myFormat '$remote_addr–$remote_user [$time_local] $request $status $body_bytes_sent $http_referer $http_user_agent $http_x_forwarded_for'; #自定义格式
      access_log  logs/access.log myFormat; #设定日志格式
      default_type application/octet-stream; #默认文件类型
      sendfile  on; #必须设为 on,如果用来进行下载等应用磁盘IO重负载应用，可设置为 off，以平衡磁盘与网络I/O处理速度，降低系统的uptime.
      charset utf-8; #默认编码
      server_names_hash_bucket_size 128; #服务器名字的hash表大小
      client_header_buffer_size 5m; #上传文件大小限制
      autoindex off; #开启目录列表访问，合适下载服务器，默认关闭。
      tcp_nopush on; #防止网络阻塞
      tcp_nodelay on; #防止网络阻塞
      keepalive_timeout 120; #长连接超时时间，单位是秒

      #FastCGI相关参数是为了改善网站的性能：减少资源占用，提高访问速度。下面参数看字面意思都能理解。
      fastcgi_connect_timeout 300;
      fastcgi_send_timeout 300;
      fastcgi_read_timeout 300;
      fastcgi_buffer_size 64k;
      fastcgi_buffers 4 64k;
      fastcgi_busy_buffers_size 128k;
      fastcgi_temp_file_write_size 128k;

      #gzip模块设置
      gzip on; #开启gzip压缩输出
      gzip_disable "MSIE [1-6]\.(?!.*SV1)";
      gzip_min_length 1k; #最小压缩文件大小
      gzip_buffers 4 16k; #压缩缓冲区
      gzip_comp_level 2; #压缩等级
      gzip_types text/plain application/x-javascript text/css application/xml;
      #压缩类型，默认就已经包含text/html，所以下面就不用再写了，写上去也不会有问题，但是会有一个warn。
      gzip_vary on;
      #limit_zone crawler $binary_remote_addr 10m; #开启限制IP连接数的时候需要使用

      #设定负载均衡的服务器列表(weigth参数表示权值，权值越高被分配到的几率越大)
      upstream mysvr {   
      server 12.15.0.106:8080 weight=3;
      server 12.15.0.108:8080 weight=2;  #热备
      }

     #虚拟主机的配置
     server{
       keepalive_requests 120; #单连接请求上限次数。
       listen 80;  #监听端口
       server_name mysvr; #定义使用www.xx.com访问(域名可以有多个，用空格隔开)
       access_log  logs/access.log  myFormat; #设定本虚拟主机的访问日志
       #方向代理默认请求
       location / {
                     #root   /root;      #定义服务器的默认网站根目录位置
                     #index index.php index.html index.htm;   #定义首页索引文件的名称
                     proxy_pass  http://mysvr;#请求转向mysvr 定义的服务器列表
                     #以下是一些反向代理的配置可删除.
                     proxy_redirect off;
                     #后端的Web服务器可以通过X-Forwarded-For获取用户真实IP
                     proxy_set_header Host $host; 
                     proxy_set_header X-Real-IP $remote_addr;
                     proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                     client_max_body_size 50m;    #允许客户端请求的最大单文件字节数
                     client_body_buffer_size 256k;  #缓冲区代理缓冲用户端请求的最大字节数，
                     proxy_connect_timeout 90;  #nginx跟后端服务器连接超时时间(代理连接超时)
                     proxy_send_timeout 90;        #后端服务器数据回传时间(代理发送超时)
                     proxy_read_timeout 90;         #连接成功后，后端服务器响应时间(代理接收超时)
                     proxy_buffer_size 256k;             #设置代理服务器（nginx）保存用户头信息的缓冲区大小
                     proxy_buffers 4 256k;               #proxy_buffers缓冲区，网页平均在32k以下的话，这样设置
                     proxy_busy_buffers_size 256k;    #高负荷下缓冲大小（proxy_buffers*2）
                     proxy_temp_file_write_size 256k;  #设定缓存文件夹大小，大于这个值，将从upstream服务器
       }

   }
}


动态的由tomcat处理，静态的由Nginx处理(在server{}里添加)。

location ~  \.(jsp|do)$ { 
        proxy_pass http://mysvr;
        proxy_set_header  X-Real-IP  $remote_addr;
}
location ~.*.(htm|html|gif|jpg|jpeg|png|bmp|swf|ioc|rar|zip|txt|flv|mid|doc|ppt|pdf|xls|mp3|wma|js|css)${  
        root dandan;  
}  



NGNIX重启
nginx/sbin/nginx -t(检查配置)
nginx/sbin/nginx
nginx/sbin/nginx -s stop
nginx/sbin/nginx -s reload


四、安装keepalive
    #yum install -y popt-devel
    #yum install psmisc
    #tar zxvf keepalived-1.2.2.tar.gz 
    #cd keepalived-1.2.2  
    #./configure --prefix=/  
    #make  
    #make install  

    
    新建检查nginx脚本
    vi /check_nginx.sh  
    
   #!/bin/bash
   if [ "$(ps -ef | grep "nginx: master process"| grep -v grep)" == "" ]
   then
      /usr/local/nginix/nginx-1.12.0/sbin/nginx
      sleep 5
   if [ "$(ps -ef | grep "nginx: master process"| grep -v grep)" == "" ]
      then
      killall keepalived
   fi
   fi
    
   chmod +x /root/check_nginx.sh


    修改配置文件
    vi /etc/keepalived/keepalived.conf
  
    #ConfigurationFile for keepalived  
    global_defs {
             notification_email {
             316846391@qq.com             #设置报警邮件地址，可以设置多个，每行一个。 需开启本机的sendmail服务
           }
             notification_email_from  jianglong@orieange.com        #设置邮件的发送地址
             smtp_server smtp.exmail.qq.com                             #设置smtp server地址
             smtp_connect_timeout 30                                #设置连接smtp server的超时时间
             router_id LVS_DEVEL                                    #表示运行keepalived服务器的一个标识。发邮件时显示在邮件主题的信息
    }
    vrrp_script check_nginx {                   ######定义监控nginx的脚本  
            script "/root/check_nginx.sh"  
            interval 2                            ######监控时间间隔  
            weight 2                              ######负载参数  
    }  
   vrrp_instance vrrptest {                   ######定义vrrptest实例  
           state BACKUP                       ######服务器状态  
           interface eth0                     ######网卡名
           virtual_router_id 51               ######虚拟路由的标志，一组lvs的虚拟路由标识必须相同，这样才能切换  
           priority 150                       ######服务启动优先级，值越大，优先级越高，BACKUP 不能大于MASTER  
           advert_int 1                       ######设定MASTER与BACKUP负载均衡器之间同步检查的时间间隔，单位是秒  
   authentication {  
           auth_type PASS                     ######设置验证类型，主要有PASS和AH两种
           auth_pass orieange                 ######认证密码，一组lvs 服务器的认证密码必须一致  
   }  
   track_script {                              ######执行监控nginx进程的脚本  
           check_nginx  
   }  
  virtual_ipaddress {                         ######设置虚拟IP地址，可以设置多个虚拟IP地址，每行一个
        12.15.0.168  
  }
  virtual_server 12.0.0.12 80 {      #设置虚拟服务器，需要指定虚拟IP地址和服务端口，IP与端口之间用空格隔开
        delay_loop 6                  #设置运行情况检查时间，单位是秒
        lb_algo rr                    #设置负载调度算法，这里设置为rr，即轮询算法
        lb_kind DR                    #设置LVS实现负载均衡的机制，有NAT、TUN、DR三个模式可选
        persistence_timeout 50        #会话保持时间，单位是秒。这个选项对动态网页是非常有用的，为集群系统中的session共享提供了一个很好的解决方案。
                                      #有了这个会话保持功能，用户的请求会被一直分发到某个服务节点，直到超过这个会话的保持时间。
                                      #需要注意的是，这个会话保持时间是最大无响应超时时间，也就是说，用户在操作动态页面时，如果50秒内没有执行任何操作，
                                      #那么接下来的操作会被分发到另外的节点，但是如果用户一直在操作动态页面，则不受50秒的时间限制
        protocol TCP                  #指定转发协议类型，有TCP和UDP两种

    real_server 12.15.0.106 80 {     #配置服务节点1，需要指定real server的真实IP地址和端口，IP与端口之间用空格隔开
        weight 3                    #配置服务节点的权值，权值大小用数字表示，数字越大，权值越高，设置权值大小可以为不同性能的服务器
                                    #分配不同的负载，可以为性能高的服务器设置较高的权值，而为性能较低的服务器设置相对较低的权值，这样才能合理地利用和分配系统资源
       TCP_CHECK {                  #realserver的状态检测设置部分，单位是秒
            connect_timeout 10      #表示3秒无响应超时
            nb_get_retry 3          #表示重试次数
            delay_before_retry 3    #表示重试间隔
            connect_port 80
        }
    }
    real_server 12.15.0.108 80 {
        weight 3
        TCP_CHECK {
            connect_timeout 10
            nb_get_retry 3
            delay_before_retry 3
            connect_port 80
        }
    }
}
}  


启动keepalived(cp keepalived /etc/init.d/)
    service keepalived start

验证
ip add show eth0



五、安装zookeeper
    #tar zxvf zookeeper-3.4.9.tar.gz
    #cd zookeeper-3.4.9/conf/
    #cp zoo_sample.cfg zoo.cfg
    修改zoo.cfg配置

    # zookeeper 定义的基准时间间隔，单位：毫秒
    tickTime=2000
    initLimit=10
    syncLimit=5
    # 数据文件夹
    dataDir=/usr/local/zookeeper/data
    # 日志文件夹
    dataLogDir=/usr/local/zookeeper/logs
    # 客户端访问 zookeeper 的端口号
    clientPort=2181

    #cd ../bin/
    #vim /etc/profile
    export ZOOKEEPER_HOME=/usr/local/zookeeper
    export PATH=$ZOOKEEPER_HOME/bin:$PATH

    启动 zookeeper 服务：
    zkServer.sh start
    zkServer.sh stop
    zkServer.sh status
    zkServer.sh restart

    firewall-cmd --zone=public --add-port=2181/tcp --permanent
    firewall-cmd --reload

    zookeeper集群

    1---修改主机名:/etc/hostname
   
    2---修改/etc/hosts
        12.15.0.106 master
        12.15.0.108 slave
    3---zookeeper配置中添加
        server.1=master:2888:3888
        server.2=slave:2888:3888

    4----在dataDir路径下创建一个myid文件。

    5----在myid文件中输入一个服务ID数字。
