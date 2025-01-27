# rw01
1. Go into terminal emulator

## Terminal
1. date
1. logger -t test whattimeisit
1. sudo cat /var/log/syslog | grep whattimeisit
1. sudo nano /etc/rsyslog.conf
1. Comment out ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
1. date
1. logger -t test whattimeisit
1. sudo cat /var/log/syslog | grep whattimeisit

***

# web01
## Terminal
1. sudo nano /etc/rsyslog.conf
1. Find ActionFileDefaultTemplate and comment out
1. logger -t test time1onweb01
1. sudo cat /var/log/messages | grep time1onweb01
1. sudo systemctl restart rsyslog
1. logger -t test time2onweb01
1. sudo cat /var/log/messages | grep time2onweb01

***

# log01
1. **Make sure tucker has sudo permissions on log01!!!!**

## Terminal
1. sudo nano /etc/rsyslog.conf
1. Find ActionFileDefaultTemplate and comment out
1. logger -t test time1onlog01
1. sudo cat /var/log/messages | grep time1onlog01
1. sudo systemctl restart rsyslog
1. logger -t test time2onlog01
1. sudo cat /var/log/messages | grep time2onlog01