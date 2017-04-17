升级理由:
  * laravel5.2以后要求php>=5.63,而ubuntu 14.04默认php版本是5.59
  * 据说php7的速度比5.6快一倍
  * 官方在5.1上用php7做单元测试全部通过 
1. 添加源
```
sudo apt-get install python-software-properties software-properties-common
sudo LC_ALL=C.UTF-8 add-apt-repository ppa:ondrej/php
sudo apt-get update
```
2. 删除原来的php5
```
sudo apt-get remove php5-common -y
// Or directly purge it including configuration files:
sudo apt-get purge php5-common -y
```
3. 安装php7(下面的命令会安装最新版本,目前是7.1)
```
apt-get install php
```
4. 安装必要的php扩展
```
apt-get install php-xml php7.1-dom php-mysql php-mbstring php-mcrypt php-gd php-curl libapache2-mod-php php-cli php-xdebug php-zip
```
5. 禁用event 模块，启用 prefork 模块
(Apache默认的 multi-processing 模块( MPM ) 是一个event 模块, 但是 php默认是使用 prefork 模块)
```
sudo a2dismod mpm_event
sudo a2enmod mpm_prefork
```

6. 在apache2中启用php模块
```
a2dismod php5
a2enmod php7.1
```

7. 配置xdebug,配置文件`/etc/php/7.1/apache2/conf.d/20-xdebug.ini`:
```
zend_extension=xdebug.so

xdebug.remote_host = 127.0.0.1
xdebug.remote_enable = 1
xdebug.remote_port = 9000
xdebug.remote_handler = dbgp
xdebug.remote_mod = req
xdebug.max_nesting_level = 200
```

#### 补充说明1: 解决service apache2 restart报的ServerName错误.编辑apache主配置文件`/etc/apache2/apache2.conf`,添加一行`ServerName localhost`

#### 补充说明2:安装php7.1后,原来的phpmyadmin将不能用,需要安装新版,参考步骤如下:
1. `cd /usr/share`
2. 下载最新版,目前是4.7.0,
```
wget https://files.phpmyadmin.net/phpMyAdmin/4.7.0/phpMyAdmin-4.7.0-all-languages.zip
```
3. 解压-更名-修改权限-做链接:
```
unzip phpMyAdmin-4.7.0-all-languages.zip
mv phpMyAdmin-4.7.0-all-languages phpmyadmin
chown www-data:www-data -R phpmyadmin
cd /var/www/html
ln -sr /usr/share/phpmyadmin .
```