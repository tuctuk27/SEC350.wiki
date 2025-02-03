# mgmt

## Terminal
1. nmtui -> IP = 192.168.150.3/24 | Default Gateway = 192.168.150.2
1. sudo adduser tucker
1. sudo usermod -aG sudo tucker
1. sudo passwd champuser

## fw01

### Terminal
1. set nat source rule 15 description "MGMT"
1. set nat source rule 15 outbound-interface eth0
1. set nat source rule 15 source address 172.16.150.0/24
1. set nat source rule 15 translation address masquerade
1. set service dns forwarding listen-address 172.16.150.2
1. set service dns forwarding allow-from 172.16.150.0/24
1. set service dns forwarding system
1. commit -> save

## Terminal
1. ssh-keygen
1. ssh-copy-id tucker@172.16.50.5
1. nano /etc/rsyslog.conf
1. cd /var/log
1. wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf
1. cat 03-sec350.conf

# log01

## Terminal
1. nano /etc/rsyslog.conf
1. Comment out Provides UDP syslog reception and Provides TCP syslog reception
1. cd /etc/rsyslog.d/
1. wget https://rawgithubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf
1. cat 03-sec350.conf

## Test
1. log01 - sysmtectl restart rsyslog
1. web01 - logger -t SEC350 Testing web01->log01 custom rsyslog configuration
1. log01 - ls -lR --color /var/log/remote-syslog/
1. log01 - cat /var/log/remote-syslog/web01-tucker/[date of log]

# web01

## Terminal
1. nano /etc/rsyslog.d/sec350-client.conf
1. put in: user.notice @172.16.50.5\nauthpriv.* @172.16.50.5

## Go on rw01
1. ssh tucker@172.16.50.3
1. Make sure to mess up password a couple times

## Go to mgmt01
1. ssh tucker@172.16.50.5
1. sudo -i
1. ls
1. cat [date].sshd.log

# log01

## Terminal
1. repo_file=/etc/yum.repos.d/CentOS-Base.repo
1. cp ${repo_file} ~/CentOS-Base.repo.backup
1. sudo sed -i s/mirrorlist.centos.org/vault.centos.org/ ${repo_file}
1. sudo sed -i s/mirror.centos.org/vault.centos.org/ ${repo_file}
1. sudo yum clean all
1. sudo yum install tree
1. cd /var/log/remote-syslog/fw01-tucker
1. clear -> tree
1. cat [date].login.log | grep FAILED