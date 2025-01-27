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