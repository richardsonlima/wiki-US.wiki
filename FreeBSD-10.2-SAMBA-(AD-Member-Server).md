Updated system
---
``` bash
freebsd-update fetch
freebsd-update install
```

Modified /etc/sysctl.conf
---
``` bash
kern.maxfiles=25600
kern.maxfilesperproc=16384
net.inet.tcp.sendspace=65536
net.inet.tcp.recvspace=65536
```

Install the “pkg” package manager and update the repository
---
``` bash
pkg
" The package management tool is not yet installed on your system.
Do you want to fetch and install it now? [y/N]: y "

pkg update
```

Install Samba 4.4
---
``` bash
pkg search samba
"p5-Samba-LDAP-0.05_2           Manage a Samba PDC with an LDAP Backend
p5-Samba-SIDhelper-0.0.0_3     Create SIDs based on G/UIDs
samba-nsupdate-9.8.6_1         nsupdate utility with GSS-TSIG support
samba-virusfilter-0.1.3_1      On-access anti-virus filter for Samba
samba36-3.6.25_3               Free SMB and CIFS client and server for Unix
samba36-libsmbclient-3.6.25_2  Shared lib from the samba package
samba36-nmblookup-3.6.25       NetBIOS Name lookup tool
samba36-smbclient-3.6.25       Samba "ftp-like" client
samba42-4.2.14                 Free SMB/CIFS and AD/DC server and client for Unix
samba43-4.3.11_1               Free SMB/CIFS and AD/DC server and client for Unix
samba44-4.4.5_1                Free SMB/CIFS and AD/DC server and client for Unix"
pkg install samba44

"The following 35 package(s) will be affected (of 0 checked):

New packages to be INSTALLED:
	samba44: 4.4.5_1
	python27: 2.7.12
	libffi: 3.2.1
	indexinfo: 0.2.4
	gettext-runtime: 0.19.8.1
	talloc: 2.1.6
	python2: 2_3
	libsunacl: 1.0
	popt: 1.16_1
	py27-iso8601: 0.1.11
	py27-setuptools27: 20.0
	py27-dnspython: 1.12.0
	openldap-client: 2.4.44
	tevent: 0.9.28
	ldb: 1.1.26
	tdb: 1.3.9,1
	gnutls: 3.4.13
	nettle: 3.2
	gmp: 5.1.3_3
	ca_root_nss: 3.26
	libtasn1: 4.8
	trousers: 0.3.13
	tpm-emulator: 0.7.4_1
	p11-kit: 0.23.2
	libidn: 1.33_1
	libinotify: 20160505
	gamin: 0.1.10_8
	glib: 2.46.2
	libiconv: 1.14_9
	perl5: 5.20.3_15
	pcre: 8.39
	libarchive: 3.2.1,1
	expat: 2.1.1_2
	lzo2: 2.09
	liblz4: 131

Number of packages to be installed: 35

The process will require 295 MiB more space.
57 MiB to be downloaded.

Proceed with this action? [y/N]: y"

```

Create /etc/krb5.conf
---
``` bash
[libdefaults]
	default_realm = DOMAIN01.LOCAL
	dns_lookup_realm = true
	dns_lookup_kdc = true
	ticket_lifetime = 24h
	renew_lifetime = 7d
	forwardable = yes
```

Update /etc/nsswitch.conf
---
``` bash
group: files winbind
passwd: files winbind
```

Create /usr/local/etc/smb4.conf
---
``` bash
[global]
	workgroup = DOMAIN01
	server string = Samba FreeBSD Server Version %v
	security = ads
	realm = DOMAIN01.LOCAL
	socket options = TCP_NODELAY IPTOS_LOWDELAY SO_RCVBUF=131072 SO_SNDBUF=131072
	use sendfile = true
	 
	idmap config * : backend = tdb
	idmap config * : range = 100000-299999
	idmap config DOMAIN01 : backend = rid
	idmap config DOMAIN01 : range = 10000-99999
	winbind separator = +
	winbind enum users = yes
	winbind enum groups = yes
	winbind use default domain = yes
	winbind refresh tickets = yes

	restrict anonymous = 2
	log file = /var/log/samba4/log.%m
	max log size = 50
			 
#============================ Share Definitions ==============================
			 
[Stage-Area-01]
	comment = Stage Area 01 Share
	path = /samba/stagearea01
	read only = no
	force group = "Domain Users"
	directory mask = 0770
	force directory mode = 0770
	create mask = 0660
	force create mode = 0660
```

Join SAMBA to the domain
---
``` bash
net ads join -U administrador
net ads testjoin
# Should report "Join is OK"
```

Enable and start SAMBA
---
``` bash
echo "winbindd_enable=YES" >> /etc/rc.conf
echo "samba_server_enable=YES" >> /etc/rc.conf
service winbindd_server start
service samba_server start
```

Test Winbind
---
``` bash
wbinfo -u
# Should return domain users
	
wbinfo -g
# Should return domain groups
	
getent passwd
# Should return domain users at the end of the list with 10000+ UIDs
	
getent group
# Should return domain groups at the end of the list with 10000+ GIDs
```
