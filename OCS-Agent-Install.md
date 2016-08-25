## Automated install for debian and ubuntu
-----

See --> https://gist.github.com/richardsonlima/e023980f6daf4adff190

1 - Clone this 
-----

git clone https://gist.github.com/e023980f6daf4adff190.git

2 - Access this
-----

``` bash
cd e023980f6daf4adff190
```

3 - Run this
-----

``` bash
chmod +x *.sh && ./Ocs_Agent_Install_Debian_Ubuntu.sh
```

## MANUAL INSTALL
1 - Step:
-----

* Deps Debian and Ubuntu 
-----

``` bash
apt-get install dmidecode libxml-simple-perl libcompress-zlib-perl libnet-ip-perl libwww-perl libdigest-md5-perl libnet-ssleay-perl 
```

-- Optional modules:
-----

``` bash
apt-get install libcrypt-ssleay-perl (to use SSL) libnet-snmp-perl (to use SNMP feature) libproc-pid-file-perl libproc-daemon-perl net-tools libsys-syslog-perl 
pciutils smartmontools read-edid nmap
```

* Deps Redhat, CentOS and Fedora
-----

``` bash
yum install perl-XML-Simple perl-Compress-Zlib perl-Net-IP perl-LWP perl-Digest-MD5 perl-Net-SSLeay
```

-- Optional modules:
-----

``` bash
yum install perl-Crypt-SSLeay perl-Net-SNMP perl-Proc-Daemon perl-Proc-PID-File perl-Sys-Syslog pciutils smartmontools monitor-edid
```

2 - Step:
-----

Download: http://www.ocsinventory-ng.org/en/download/download-agent.html

``` bash
tar xvzf Ocsinventory-Agent-2.0.x.tar.gz
cd Ocsinventory-Agent-2.0.x
```

``` bash
env PERl_AUTOINSTALL=1 perl Makefile.PL && make && make install && perl postinstl.pl --nowizard --server=http://YOUR-SERVER/ocsinventory --crontab --tag=YOUR-TAG --debug --logfile=/var/log/ocsinventory-agent.log --download
```