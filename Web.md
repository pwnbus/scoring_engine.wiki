## Ubuntu 16.04
[Not have a scoring_engine python environment setup?](https://github.com/pwnbus/scoring_engine/wiki/Environment)

### Install MySQL Server  
`apt-get install mysql-server`  
todo improve details

### Install Nginx

### Setup SSL in Nginx
`mkdir /etc/nginx/ssl`  
`cd /etc/nginx/ssl`  
`openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout server.key -out server.crt`