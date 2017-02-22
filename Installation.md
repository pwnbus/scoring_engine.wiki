# Worker
## Ubuntu 16.04
### Install dependencies via apt-get
`apt-get install -y python3.5 wget git`
### Create worker user
`useradd -m worker`
### Download and Install pip
`wget -O ~/get-pip.py https://bootstrap.pypa.io/get-pip.py`  
`python3.5 ~/get-pip.py`
### Setup virtualenvironment
`pip install virtualenv`  
`su worker`  
`cd ~/`   
`mkdir ~/scoring_engine`  
`virtualenv -p /usr/bin/python3.5 ~/scoring_engine/env`
### Setup src directory
`git clone https://github.com/pwnbus/scoring_engine ~/scoring_engine/src`  
`chmod 755 ~/scoring_engine/env/bin/activate`  
### Install scoring_engine src python dependencies
`source ~/scoring_engine/env/bin/activate`  
`pip install -e ~/scoring_engine/src/`
### Setup Worker service (run as root)
`cp /home/worker/scoring_engine/src/configs/worker.service /etc/systemd/system/scoring_engine-worker.service`  
### Modify configuration (change REDIS host/port/password fields to main engine host)
`vi ~/scoring_engine/src/engine.conf`

### Start worker service (must run as root)
`systemctl start scoring_engine-worker`
### Monitor worker
`journalctl -f _SYSTEMD_UNIT=scoring_engine-worker.service`


# Engine
## Ubuntu 16.04
### Install Redis
`apt-get install redis-server`
### Setup Redis to listen on external interface (so workers can access it on another host)
`vi /etc/redis/redis.conf`  
Modify "bind 127.0.0.1" to "bind 0.0.0.0"  
`systemctl restart redis`

### Install MySQL Server  
`apt-get install mysql-server`


# Web
## Ubuntu 16.04
* Modify engine.conf
* 'py.test tests' should not return any errors

# Using Docker
## Start docker server (depending on your local machine)
## Build Docker Image
`docker build -t scoring_engine-worker .`
