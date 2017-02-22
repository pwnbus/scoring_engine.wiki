## Ubuntu 16.04
[Not have a scoring_engine python environment setup?](https://github.com/pwnbus/scoring_engine/wiki/Environment)
### Install dependencies via apt-get
`apt-get install -y python3.5 wget git`
### Modify hostname
`hostname worker-<id>`
### Create worker user
`useradd -m worker`
### Download and Install pip
`wget -O /root/get-pip.py https://bootstrap.pypa.io/get-pip.py`  
`python3.5 /root/get-pip.py`  
`rm /root/get-pip.py`
### Setup virtualenvironment
`pip install virtualenv`  
`su worker`  
`cd ~/`   
`mkdir /home/worker/scoring_engine`  
`virtualenv -p /usr/bin/python3.5 /home/worker/scoring_engine/env`
### Setup src directory
`git clone https://github.com/pwnbus/scoring_engine /home/worker/scoring_engine/src`  
`chmod 755 /home/worker/scoring_engine/env/bin/activate`  
### Install scoring_engine src python dependencies
`source /home/worker/scoring_engine/env/bin/activate`  
`pip install -e /home/worker/scoring_engine/src/`
### Setup Worker service (run as root)
`cp /home/worker/scoring_engine/src/configs/worker.service /etc/systemd/system/scoring_engine-worker.service`  
### Modify configuration
Change REDIS host/port/password fields to main engine host  
`vi /home/worker/scoring_engine/src/engine.conf`

### Start worker service (must run as root)
`systemctl start scoring_engine-worker`
### Monitor worker
`journalctl -f _SYSTEMD_UNIT=scoring_engine-worker.service`