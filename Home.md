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
`

        ServerAlias www.baharehsafa.com
        DocumentRoot /var/www/baharehsafa
        ServerAdmin admin@baharehsafa.com
        <Directory /var/www/baharehsafa.com>
                Options Indexes FollowSymLinks MultiViews
                AllowOverride All
                Require all granted
        </Directory>`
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