Welcome to the ubuntu wiki!
### MySQL Command to Import files

`mysql -u username -p database_name < file.sql`

### MYSQL
right version of MYSQL module for PHP:
`apt-get install php7.0-mysql`
<br>
**restart apache**
`CREATE USER 'username'@'localhost' IDENTIFIED BY 'the_password';`
privilage: 
`GRANT ALL PRIVILEGES ON *.* TO 'user_name'@'localhost' WITH GRANT OPTION;`


### Apache Modules
Enable rewrite module, in /etc/apache2/sites-available/000-default.conf:
`<Directory /var/www/html>
                Options Indexes FollowSymLinks MultiViews
                AllowOverride All
                Require all granted
        </Directory>/etc/apache2/sites-available`
