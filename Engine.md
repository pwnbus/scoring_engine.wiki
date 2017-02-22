## Ubuntu 16.04
[Not have a scoring_engine python environment setup?](https://github.com/pwnbus/scoring_engine/wiki/Environment)
### Install Redis
`apt-get install redis-server`

### Setup Redis to listen on external interface
`vi /etc/redis/redis.conf`  
Modify "bind 127.0.0.1" to "bind 0.0.0.0"  
`systemctl restart redis`

### Install MySQL Server  
`apt-get install mysql-server`  
todo improve details

### Setup Engine service (run as root)
`cp /home/engine/scoring_engine/src/configs/engine.service /etc/systemd/system/scoring_engine-engine.service`  

### Modify configuration
`vi /home/engine/scoring_engine/src/engine.conf`

### Start engine service (must run as root)
`systemctl start scoring_engine-engine`
### Monitor engine
`journalctl -f _SYSTEMD_UNIT=scoring_engine-engine.service`