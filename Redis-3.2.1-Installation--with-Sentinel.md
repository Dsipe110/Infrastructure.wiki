# Redis 3.2.1 Installation /w Sentinel

## Install Redis-Server
>### Edit the APT Repository
`sudo nano /etc/apt/sources.list`
#### Add the Following Lines
    deb http://packages.dotdeb.org wheezy all
    deb-src http://packages.dotdeb.org wheezy all
### Add the Key to APT
`wget -q -O - http://www.dotdeb.org/dotdeb.gpg | sudo apt-key add -`
### Update the APT Repository
`sudo apt-get update`
### Install redis-server through APT
`sudo apt-get install redis-server`
### Install redis-sentinel through APT
`sudo apt-get install redis-sentinel`

## Configuration of Redis Server
>### Redis Configuration File
#### Copy the redis.conf File to Product Specific
    sudo cp /etc/redis/redis.conf /etc/redis/redis_product.conf
    sudo chown redis:redis /etc/redis/redis_product.conf
#### Edit redis_product.conf File
##### Network Section Changes
    bind 0.0.0.0
    port "product_port"
##### General Section Changes
    pidfile "/var/run/redis/redis_product/redis_product.pid"
    logfile "/var/log/redis/redis_product.log"
##### Snapshotting Section Changes
    #save 900 1
    #save 300 10
    #save 60 10000
    dir "/var/lib/redis"
##### Replication Section Changes
    slaveof "master_IP" "master_port"
#### Create the lib directory
    sudo mkdir /var/lib/redis_product
    sudo chown redis:redis /var/lib/redis_product
#### Copy the bin folder
    sudo cp /usr/bin/redis-server /usr/bin/redis_product
#### Create the Directory in /var/run/redis and Change Permissions
    sudo mkdir /var/run/redis/redis_product
    sudo chown redis:redis /var/run/redis/redis_product
#### Copy the /etc/init.d/redis-server File to Product Specific
    sudo cp /etc/init.d/redis-server /etc/init.d/redis_product
#### Edit the /etc/init.d/redis_product File
##### Change the Following
    DAEMON=/usr/bin/redis_product
    DAEMON_ARGS=/etc/redis/redis_product.conf
    NAME=redis_product
    DESC=redis_product
    RUNDIR=/var/run/redis/redis_product
    PIDFILE=$RUNDIR/redis_product.pid
#### Add Startup Entries
    sudo update-rc.d redis_product defaults
    sudo update-rc.d redis_product enable
#### Start the new redis_product Service
`sudo service redis_product start`

## Configuration of Redis Sentinel
>### Redis Sentinel Configuration File
#### Edit sentinel.conf File
    bind 0.0.0.0
    loglevel debug