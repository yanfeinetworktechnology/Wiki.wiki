Welcome to the Yanfei wiki!
# 环境配置和常用命令
 ## 一键搭建ss脚本
1. `git clone https://github.com/flyzy2005/ss-fly`
1. `ss-fly/ss-fly.sh -i flyzy2005.com 1024`
### 或
1. `yum -y install wget`
1. `wget -O /root/shadowsocks.sh https://raw.githubusercontent.com/teddysun/shadowsocks_install/master/shadowsocks.sh`
1. `sh /root/shadowsocks.sh install`
1. `git clone http://github.com/flyzy2005/ss-fly`
## 运行搭建ss脚本代码
1. `ss-fly/ss-fly.sh -i flyzy2005.com 1024`
## 重启阿帕奇服务器:`sudo /etc/init.d/apache2 restart`
1. `vi /etc/apache2/apache2.conf`
1. `vi /etc/apache2/sites-enabled/000-default.conf`
1. `sudo cp /root/exempt-front /var/www/html`
## 创建sql用户
1. `CREATE USER 'debian-sys-maint'@'localhost' IDENTIFIED BY 'su4B1V2efWUxbRSm';`
1. `GRANT ALL ON *.* TO 'debian-sys-maint'@'localhost';`
1. `flush privileges;`
## github推新项目：
1. `git init`
1. `git add`
1. `git commit -m “first-commit”`
1. `git remote add origin`
1. `git@github.com:YourName/YourRepositroy.git`
1. `git push -u origin master`(不行就`git push origin master --force`)
## git公私钥：
1. `ssh-keygen -t rsa -C 791150351@qq.com` （接着按三个回车）
1. `cat ~/.ssh/id_rsa.pub`
### 复制，打开github 
1. 点自己头像
1.  settings
1. SSH and GPG keys 
1. New SSH key
## Mysql远程访问
1. `use mysql;`
1. `update user set host = '180.102.108.30' where user = 'lhd791150351';`
1. `select host, user from user;`
1. `FLUSH PRIVILEGES;`

1. `grant all privileges on *.* to ' lhd791150351'@'180.102.108.30'identified by 'LHDqzmp1234.' with grant option;`
1. `FLUSH PRIVILEGES;`
## 服务器前台运行jar
1. `Java -jar XXX.jar –server.port=1024`
后台运行jar
1. `nohup java -jar XXX.jar –server.port=1024`
## 查看端口号：
`netstat -tln`
## linux如何查看端口被哪个进程占用？
1. `lsof -i:端口号`
1. `netstat -tunlp|grep 端口号`
都可以查看指定端口被哪个进程占用的情况
在centos下, 无法使用命令lsof, 出现以下信息:
`  # lsof -i:3690`
`-bash: lsof: command not found`
###  解决方法
我们可以通过yum来安装:
`# yum install lsof`
移动文件夹
`mv /usr/sp/git-project/web/dist /usr/sp/apache-tomcat-8.5.29/webapps`
递归拷贝文件夹
`cp -r /usr/sp/sp/web/dist /usr/sp/apache-tomcat-8.5.29/webapps`
## centOS7环境下安装jdk1.8
### 首先下载jdk1.8  去官网下载jdk：
`http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html  `
### 解压到指定的目录  解压命令 
1. 若后缀为.tar.gz，使用`tar -xzvf jdk-8u201-linux-x64.tar.gz   //安装到当前目录下`
1. `tar -zxvf jdk-8u201-linux-x64.tar.gz -C /usr/local/java/   //安装到指定目录下`
1. 然后修改配置文件  就相当与设置环境变量
### 编辑/etc/下的profile文件，配置环境变量
1. `[root@bogon software]# vim /etc/profile`
1. `export JAVA_HOME=/usr/local/java/jdk1.8.0_101`
1. `export JRE_HOME=${JAVA_HOME}/jre`
1. `export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib`
1. `export PATH=${JAVA_HOME}/bin:$PATH`
使/etc/profile生效
`[root@bogon jdk1.8.0_101]# source /etc/profile`