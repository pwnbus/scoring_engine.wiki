## Ubuntu 16.04
[Not have a scoring_engine python environment setup?](https://github.com/pwnbus/scoring_engine/wiki/Environment)
### Install Redis
`apt-get install -y redis-server`

### Setup Redis to listen on external interface
`sed -i -e 's/bind 127.0.0.1/bind 0.0.0.0/g' /etc/redis/redis.conf`  
`systemctl restart redis`  
`systemctl enable redis`

### Setup Engine service (run as root)
`cp /home/engine/scoring_engine/src/configs/engine.service /etc/systemd/system/scoring_engine-engine.service`  

### Modify configuration
`vi /home/engine/scoring_engine/src/engine.conf`

### Start engine service (must run as root)
`systemctl start scoring_engine-engine`
### Monitor engine
`journalctl -f _SYSTEMD_UNIT=scoring_engine-engine.service`