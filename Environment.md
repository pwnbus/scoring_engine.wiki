### Install dependencies via apt-get
`apt-get update`  
`apt-get install -y python3.5 wget git`

### Create engine user
`useradd -m engine`

### Download and Install pip
`wget -O /root/get-pip.py https://bootstrap.pypa.io/get-pip.py`  
`python3.5 /root/get-pip.py`  
`rm /root/get-pip.py`

### Create log file locations
`mkdir /var/log/scoring_engine`

### Setup virtualenvironment
`pip install virtualenv`  
`su engine`  
`cd ~/`  
`mkdir /home/engine/scoring_engine`  
`virtualenv -p /usr/bin/python3.5 /home/engine/scoring_engine/env`

### Setup src directory
`git clone https://github.com/pwnbus/scoring_engine /home/engine/scoring_engine/src` 

### Install scoring_engine src python dependencies
`source /home/engine/scoring_engine/env/bin/activate`  
`pip install -e /home/engine/scoring_engine/src/`  

## If mysql is the database server
Run as root  
`apt-get install -y python3.5-dev build-essential libmysqlclient-dev`  
`su engine`  
`source /home/engine/scoring_engine/env/bin/activate`  
`pip install mysqlclient`