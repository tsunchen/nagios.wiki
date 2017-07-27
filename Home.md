Welcome to the nagios wiki!

[2017-07-25]:
nagios探究步骤：
[nagios]
yum -y install httpd php mysql-devel php-mysql mysql 
groupadd nagcmd
useradd -G nagcmd nagios
id nagios
usermod -a -G nagcmd apache
(download nagios core, nagios plugins)
tar xf nagios-[dlversion]
cd nagios
./configure  --sysconfdir=/etc/nagios --with-command-group=nagcmd --enable-event-broker
make all
make install
make install-init
make install-commandmode
make install-config
make install-webconf

htpasswd -c /etc/nagios/htpasswd.users nagiosadmin
[nag]/[nag]
cd /etc/httpd/conf.d/
less nagios.conf
service httpd start
chkconfig --add nagios
chkconfig nagios on
service nagios start
Starting nagios (via systemctl):  [  OK  ]

tar xf nagios-plugins-[dlversion]
cd nagios-plugins-[dlversion]
./configure --with-nagios-user=nagios --with-nagios-group=nagios
make
make install
service nagios start
setenforce 0
