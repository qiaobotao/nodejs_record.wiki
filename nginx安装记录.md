### 安装环境：
Ubuntu 14.04（14年4月份版本）
### 步骤如下：
1. 执行 $sudo apt-get install nginx
      ubuntu安装Nginx之后的文件结构大致为：

      所有的配置文件都在/etc/nginx下，并且每个虚拟主机已经安排在了/etc/nginx/sites-available下

      启动程序文件在/usr/sbin/nginx

      日志放在了/var/log/nginx中，分别是access.log和error.log

      并已经在/etc/init.d/下创建了启动脚本nginx

      默认的虚拟主机的目录设置在了/usr/share/nginx/www

2. 启动 $sudo /etc/init.d/nginx start （针对在线安装后，启动方式）
3. 修改端口
   修改nginx的配置文件nginx.conf，将一下这一行

       listen 80;

    修改为

       listen 8080;
