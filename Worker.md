## Ubuntu 16.04
[Not have a scoring_engine python environment setup?](https://github.com/pwnbus/scoring_engine/wiki/Environment)

### Modify hostname
`hostname <INSERT CUSTOM HOSTNAME HERE>`

### Setup Worker service (run as root)
`cp /home/worker/scoring_engine/src/configs/worker.service /etc/systemd/system/scoring_engine-worker.service`  

### Modify configuration
Change REDIS host/port/password fields to main engine host  
`vi /home/worker/scoring_engine/src/engine.conf`

### Start worker service (must run as root)
`systemctl start scoring_engine-worker`

### Monitor worker
`journalctl -f _SYSTEMD_UNIT=scoring_engine-worker.service`