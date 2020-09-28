Welcome to the wordpress-on-centos wiki!

## 1. Install CentOS

1. Download CentOS 8 iso image from http://isoredirect.centos.org/centos/8/isos/x86_64/
1. Copy ths iso to USB drive
1. Insert the USB drive to the Dell T30 server
1. Power on Dell T30, and hit F12 to enter to boot menu
1. Select boot from USB, and follow the instruction to load CentOS
 > NOTE: we need setup software mirror (RAID1) on 2 x 2 TB disks

## 2. Install wordpress on CentOS

1. Install mariadb, apache, php
>  dnf install mariadb-server httpd php-json php-mysqlnd php-fpm 

2. Enable / Start mariadb and apahce web server
>  systemctl enable --now mariadb httpd

3. Open firewall for https traffic
> firewall-cmd --permanent --zone=public --add-service=https
> firewall-cmd --reload

4. Secure mariadb and set the root password
>  mysql_secure_installation

5. Create the database "wordpress" and give the user "admin" access to the new created "wordpress" database with password xxx

> mysql -u root -p     <<BR>>
> mysql> CREATE DATABASE wordpress; <<BR>>
> mysql> CREATE USER `admin`@`localhost` IDENTIFIED BY 'xxx';  <<BR>>
> mysql> GRANT ALL ON wordpress.* TO `admin`@`localhost`;  <<BR>>
> mysql> FLUSH PRIVILEGES;  <<BR>>
> mysql> exit <<BR>>



