# MySQL 5.5 Install Guide on 12.04 LTS
#### (m/s) This Step is done for both master and slave
## Update Operating System (m/s)
>### Update APT
`sudo apt-get update`
### Upgrade from APT
`sudo apt-get upgrade`

## Installing MySQL 5.5
>### Install from APT 
##### Install MySQL Server and Create Your Root User. (m/s)
`sudo apt-get install mysql-server-5.5`
##### Install MySQL Python Dependency (for sleeping queries script)(m/s)
`sudo apt-get install python-mysqldb`
##### Create Replication User and Set Permissions. (m)
`mysql -u root -p`
>
    CREATE USER 'repl_user'@'%' IDENTIFIED by 'replication_password';
    GRANT REPLICATION SLAVE ON *.* TO 'repl_user'@'%';
    FLUSH PRIVILEGES;
##### Obtain the Replication Master Binary Log Coordinates (m)
###### Open two ssh sessions to the master
###### Session 1 - Lock Tables
`FLUSH TABLES WITH READ LOCK;`
###### Session 2 - Note: Filename & Position
`SHOW MASTER STATUS;`
###### Session 1 - Unlock Tables
`UNLOCK TABLES;`
>
##### Update the Slave Configuration to Recognize the New Master. (s)
###### Log into MySQL on the Slave
`mysql -u root -p`
>
    CHANGE MASTER TO
    MASTER_HOST='master_IP',
    MASTER_USER='replication_user_name',
    MASTER_PASSWORD='replication_password',
    MASTER_LOG_FILE='recorded_log_filename',
    MASTER_LOG_POS=recorded_log_position;
>
##### Start the Slave in MySQL (s)
`slave start;`
>
##### Monitor the Replication Status for Errors (s)
`show slave status\G`