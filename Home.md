Welcome to the ubuntu wiki!

```sudo apt-get update```
```sudo apt-get install apache2```
change the security group in the instance
### MySQL Command to Import files

`mysql -u username -p database_name < file.sql`

### MYSQL
```sudo apt-get install mysql-server```
```sudo mysql_secure_installation```
## Install PHP
```sudo apt-get install php libapache2-mod-php```
right version of MYSQL module for PHP:
`apt-get install php7.0-mysql`
<br>


Decompress the tar file in ubuntu:
`tar -zxf mysql-connector-java-5.1.48.tar.gz`
**restart apache**
`CREATE USER 'username'@'localhost' IDENTIFIED BY 'the_password';`
if an error occurred when creating user:
`uninstall plugin validate_password;`
privilage: 
`GRANT ALL PRIVILEGES ON *.* TO 'user_name'@'localhost' WITH GRANT OPTION;`


### Apache Modules
Enable rewrite module, in /etc/apache2/sites-available/000-default.conf:





`<Directory /var/www/html>
                Options Indexes FollowSymLinks MultiViews
                AllowOverride All
                Require all granted
        </Directory>/etc/apache2/sites-available`

To get the status of apache2 in Ubuntu:
`sudo systemctl status apache2`

# Virtual Host
To create virtual host to host as many domains as you want:
create new directory:
`sudo mkdir /var/www/shokoufehsafa.com`
open etc/apache2/sites-available and copy 000-default.conf and name it example.com by this command `sudo cp -i 000-default.conf example.com.conf` and copy this part above the error log command:
```apache2
<VirtualHost *:80>
        # The ServerName directive sets the request scheme, hostname and port that
        # the server uses to identify itself. This is used when creating
        # redirection URLs. In the context of virtual hosts, the ServerName
        # specifies what hostname must appear in the request's Host: header to
        # match this virtual host. For the default virtual host (this file) this
        # value is not decisive as it is used as a last resort host regardless.
        # However, you must set it for any further virtual host explicitly.
        #ServerName www.example.com

        ServerName baharehsafa.com
        ServerAlias www.baharehsafa.com
        DocumentRoot /var/www/baharehsafa.com
        ServerAdmin admin@baharehsafa.com
        <Directory /var/www/baharehsafa.com>
         #Options Indexes FollowSymLinks MultiViews
          #AllowOverride All
           #Require all granted
                <IfModule mod_rewrite.c>
                RewriteEngine On
                RewriteBase /
                RewriteRule ^index\.php$ - [L]
                RewriteCond %{REQUEST_FILENAME} !-f
                RewriteCond %{REQUEST_FILENAME} !-d
                RewriteRule . /index.php [L]
        </IfModule>
        #RewriteEngine On
        #RewriteCond %{REQUEST_FILENAME} !-f
        #RewriteCond %{REQUEST_FILENAME} !-d
        #RewriteRule ^(.*)$ $1.php [L]
        </Directory>
        #Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
        #error, crit, alert, emerg.
        #It is also possible to configure the loglevel for particular
        #modules, e.g.
        #LogLevel info ssl:warn

        ErrorLog ${APACHE_LOG_DIR}/error.log
        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

        # For most configuration files from conf-available/, which are
        # enabled or disabled at a global level, it is possible to
        # include a line for only one particular virtual host. For example the
        # following line enables the CGI configuration for this host only
        # after it has been globally disabled with "a2disconf".
        #Include conf-available/serve-cgi-bin.conf
</VirtualHost>

# vim: syntax=apache ts=4 sw=4 sts=4 sr noet
```
activate rewrute module for Apache:
`sudo a2enmod rewrite`
make sure you have 777 access by running this command:
` sudo chmod -R 777 /var/www` 
and check the status by this command:
` stat -c %a /var/www`
run this command to enable the website through Apache:
`sudo a2ensite baharehsafa.com.conf`
and disable all other which are not used:
`sudo a2dissite 000-default.conf`


To create nested directories:
```sudo mkdir -p /hadoop_basic/hdfs```



To disable firewall:
```sudo ufw disable```
### remove java

```sudo apt-get autoremove openjdk-7-jre```


### Copy file from local to remote server
```scp -i /Users/piotr.koper/Downloads/big_data_new.pem /Users/piotr.koper/Downloads/big_data_new.pem ubuntu@ec2-54-166-243-232.compute-1.amazonaws.com:/home/ubuntu/dl```


### user for the namenode

```export HDFS_NAMENODE_USER="root"
export HDFS_DATANODE_USER="root"
export HDFS_SECONDARYNAMENODE_USER="root"
export YARN_RESOURCEMANAGER_USER="root"
export YARN_NODEMANAGER_USER="root"```

### IP Address
to show IP Address in Ubuntu:
```ip addr show```