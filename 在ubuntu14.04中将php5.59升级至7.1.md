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
apt-get install php-mysql php-mbstring php-mcrypt php-gd php-curl libapache2-mod-php php-cli
```