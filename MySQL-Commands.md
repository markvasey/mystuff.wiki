# Common Commands

* [DevOps Intsall blog](https://blog.devops.dev/mysql-installation-and-configuration-on-linux-mint-a01759a1e30a)
* [Installing Graphical MS SQL Clients](https://askubuntu.com/questions/788197/graphical-ms-sql-clients-for-a-ubuntu-desktop)

## Get version
`mysql --version`

## Get Status
`sudo systemctl status mysql`

## Start service
`sudo systemctl start mysql`

## Stop service
`sudo systemctl stop mysql`

## Launch Terminal
`mysql`

## Launch Terminal as root
`sudo mysql -u root`

In mysql prompt:

This changes the root password to "password"

`SELECT user,host,authentication_string,plugin FROM mysql.user WHERE user='root';`\
`ALTER USER 'root'@'localhost' IDENTIFIED WITH 'mysql_native_password' BY 'password';`\
`FLUSH PRIVILEGES;`\
`quit`

### Logging into mysql with root and password:

`sudo mysql -u root -p`\
then enter "password"
