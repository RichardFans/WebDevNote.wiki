## Step 1: Install software-properties-common
```
sudo apt-get install software-properties-common
````
## Step 2: Fetch MariaDB signing key from Ubuntu’s key server.

```
sudo apt-key adv --recv-keys --keyserver hkp://keyserver.ubuntu.com:80 0xF1656F24C74CD1D8
```

## Step 3: add MariaDB repository to your system.

```
sudo add-apt-repository 'deb [arch=amd64,i386] http://sgp1.mirrors.digitalocean.com/mariadb/repo/10.1/ubuntu trusty main'
```

## Step 4: update local package index and install mariadb-server
```
sudo apt-get update && sudo apt-get install mariadb-server mariadb-client
```