#### 过去在服务器中跑laravel 5.1时,php用的5.59,mysql driver返回的全是字符串,现在要在同一个服务器上跑laravel 5.4+ php7.1的项目,php 7.1 的mysql driver只支持以对应数据类型返回,这就造成和原有工程的冲突,要修改原5.1的工程已不可能(工作量太大),只能想办法在服务器上跑两个php的版本(multi php version in apache2).
#### 接[上一节](https://github.com/RichardFans/WebDevNote/wiki/%E5%9C%A8ubuntu14.04%E4%B8%AD%E5%B0%86php5.59%E5%8D%87%E7%BA%A7%E8%87%B37.1).在[上一节](https://github.com/RichardFans/WebDevNote/wiki/%E5%9C%A8ubuntu14.04%E4%B8%AD%E5%B0%86php5.59%E5%8D%87%E7%BA%A7%E8%87%B37.1)中已经完成了在ubuntu 安装php7.1的工作,并且还删除了php5,这一节就从重新安装php5开始吧
  
1. 重新安装php5:
```shell
 apt-get install php5 php5-mysql php5-mcrypt php5-gd php5-curl libapache2-mod-php5 php5-xdebug
```
2. 为apache2安装fastcgi等相关模块
```shell
 apt-get install libapache2-mod-fastcgi apache2-mpm-worker apache2-suexec
```
3. 安装php5和php7.1的fpm和cgi扩展
```shell
apt-get install php5-fpm php5-cgi
apt-get install php-fpm php-cgi
```
4. 为php5和php7.1分别创建cgi执行脚本
```shell
mkdir /var/www/cgi-bin
vim /var/www/cgi-bin/php5.fcgi # 编辑内容在下面
vim /var/www/cgi-bin/php71.fcgi # 编辑内容在下面
chown www-data:www-data -R /var/www/cgi-bin
chmod +x /var/www/cbi-bin/php* # 赋予两个脚本可执行权限
```
  * php5.fcgi的内容:
```shell
#!/bin/sh
PHPRC="/etc/php5/cgi/php.ini"
export PHPRC
PHP_FCGI_CHILDREN=8
export PHP_FCGI_CHILDREN
PHP_FCGI_MAX_REQUESTS=3000
export PHP_FCGI_MAX_REQUESTS
PHP_CGI=/usr/bin/php5-cgi
exec $PHP_CGI
```
  * php71.fcgi的内容:
```shell
#!/bin/sh
PHPRC="/etc/php/7.1/cgi/php.ini"
export PHPRC
PHP_FCGI_CHILDREN=8
export PHP_FCGI_CHILDREN
PHP_FCGI_MAX_REQUESTS=3000
export PHP_FCGI_MAX_REQUESTS
PHP_CGI=/usr/bin/php-cgi7.1
exec $PHP_CGI
```
5. 编辑fastcgi配置文件(`/etc/apache2/mods-available/fastcgi.conf`)如下:
```apache2
ScriptAlias /cgi-bin-php/ /var/www/cgi-bin/
<IfModule mod_fastcgi.c>
  AddHandler fastcgi-script .fcgi
  #FastCgiWrapper /usr/lib/apache2/suexec
  FastCgiIpcDir /var/lib/apache2/fastcgi
  FastCgiServer /var/www/cgi-bin/php5.fcgi
  FastCgiServer /var/www/cgi-bin/php71.fcgi
</IfModule>
```
