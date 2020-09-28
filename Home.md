Welcome to the wordpress-on-centos wiki!

# 1. Install CentOS

1. Download CentOS 8 iso image from http://isoredirect.centos.org/centos/8/isos/x86_64/
1. Copy ths iso to USB drive
1. Insert the USB drive to the Dell T30 server
1. Power on Dell T30, and hit F12 to enter to boot menu
1. Select boot from USB, and follow the instruction to load CentOS
 > NOTE: we need setup software mirror (RAID1) on 2 x 2 TB disks

# 2. install wordpress on CentOS

1. Install mariadb, apache, php
 dnf install php-mysqlnd php-fpm mariadb-server httpd tar curl php-json

***

# 3. setup apache / SSL


