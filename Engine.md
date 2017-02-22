## Ubuntu 16.04
### Install Redis
`apt-get install redis-server`
### Setup Redis to listen on external interface
`vi /etc/redis/redis.conf`  
Modify "bind 127.0.0.1" to "bind 0.0.0.0"  
`systemctl restart redis`

### Install MySQL Server  
`apt-get install mysql-server`  
todo improve details