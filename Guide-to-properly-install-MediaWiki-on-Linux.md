1) Set up Linux server how you normally would (nmtui, SSH security, etc)
<br />**The next steps are commands to be run on blog01**
2) sudo dnf install epel-release dnf-utils http://rpms.remirepo.net/enterprise/remi-release-9.rpm
3) sudo dnf module reset php
4) sudo dnf module enable php:remi-8.1
5) sudo dnf install httpd httpd-tools mariadb-server mariadb php php-mysqlnd php-gd php-xml php-intl php-mbstring php-json php-curl wget
6) sudo systemctl start httpd
7) sudo systemctl enable httpd
8) sudo systemctl start mariadb
9) sudo systemctl enable mariadb
10) sudo firewall-cmd --add-service=http --permanent
11) sudo firewall-cmd --add-service=https --permanent
12) sudo firewall-cmd --reload
13) sudo firewall-cmd --list-all
14) sudo mariadb-secure-installation <br> a. Press Y for everything
15) sudo mariadb -u root -p
<br />**Once in the MariaDB command line area**
16) CREATE DATABASE mediawikidb;
17) GRANT ALL PRIVILEGES ON mediawikidb.* TO 'wikiuser'@'localhost' IDENTIFIED BY 'p4ssw0rd' WITH GRANT OPTION;
18) FLUSH PRIVILEGES;
19) SHOW GRANTS FOR 'wikiuser'@'localhost';
20) quit
<br />**Back to regular Linux terminal**
21) cd /var/www/
22) wget https://releases.wikimedia.org/mediawiki/1.41/mediawiki-1.41.0.tar.gz
23) tar -zxpvf mediawiki-1.41.0.tar.gz
24) mv mediawiki-1.41.0 mediawiki
25) sudo chown -R apache:apache /var/www/mediawiki
26) sudo restorecon -FR /var/www/mediawiki/
27) sudo nano /etc/httpd/conf.d/mediawiki.conf
<br />**Inside nano**<br>
<VirtualHost *:80>

ServerName blog01-conor.conor.local<br>
ServerAlias blog01-conor.conor.local<br>
ServerAdmin conor.cadorette-adm@conor.local<br>
DocumentRoot /var/www/mediawiki<br>

ErrorLog /var/log/httpd/blog01-conor.conor.local_error.log<br>
CustomLog /var/log/httpd/blog01-conor.conor.local_access.log combined<br>

<Directory /var/www/mediawiki/><br>
Options FollowSymlinks<br>
AllowOverride All<br>
Require all granted<br />
</Directory>

</VirtualHost>
<br />

**Back out**

28) sudo apachectl configtest
29) sudo systemctl restart httpd
<br />**On AD02 server**
30) Type blog01-conor.conor.local into Firefox
31) Click set up wiki link
32) Click through until you reach LocalSettings.php, make sure to note password and make the wiki public.
33) Download the LocalSettings.php file
34) Enter in the following command on ad02: scp [FILE PATH FOR LOCALSETTINGS.PHP] [HOME DIRECTORY FOR CONOR ON BLOG01]
<br />**Back to Linux box**
35) Verify success by catting the file transferred over
36) mv LocalSettings.php /var/www/mediawiki
37) sudo chown apache:apache /var/www/mediawiki/LocalSettings.php
38) restorecon -r /var/www/mediawiki
<br />**Final Step**
39) Modify to your heart's content per the assignment

If there any issues, refer to the sources below

Source 1: https://www.howtoforge.com/how-to-install-mediawiki-on-rocky-linux-9/ until the "You will see additional instructions to complete the MediaWiki installation:
Source 2: https://linuxvox.com/blog/scp-from-windows-to-linux/