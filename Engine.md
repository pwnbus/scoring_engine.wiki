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


### Install dependencies via apt-get
`apt-get install -y python3.5 wget git`
### Modify hostname
`hostname engine`
### Create engine user
`useradd -m engine`
### Download and Install pip
`wget -O /root/get-pip.py https://bootstrap.pypa.io/get-pip.py`  
`python3.5 /root/get-pip.py`  
`rm /root/get-pip.py`
### Setup virtualenvironment
`pip install virtualenv`  
`su engine`  
`cd ~/`   
`mkdir /home/engine/scoring_engine`  
`virtualenv -p /usr/bin/python3.5 /home/engine/scoring_engine/env`
### Setup src directory
`git clone https://github.com/pwnbus/scoring_engine /home/engine/scoring_engine/src`  
`chmod 755 /home/engine/scoring_engine/env/bin/activate`  
### Install scoring_engine src python dependencies
`source /home/engine/scoring_engine/env/bin/activate`  
`pip install -e /home/engine/scoring_engine/src/`
### Setup Engine service (run as root)
`cp /home/engine/scoring_engine/src/configs/engine.service /etc/systemd/system/scoring_engine-engine.service`  
### Modify configuration
`vi /home/engine/scoring_engine/src/engine.conf`

### Start engine service (must run as root)
`systemctl start scoring_engine-engine`
### Monitor engine
`journalctl -f _SYSTEMD_UNIT=scoring_engine-engine.service`