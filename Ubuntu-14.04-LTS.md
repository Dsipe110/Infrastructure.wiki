# Ubuntu 14.04 LTS Install and Setup Guide
## Update Operating System
>### Update APT
`sudo apt-get update`
### Upgrade from APT
`sudo apt-get upgrade`

## Installing SNMP
>### Install from APT 
`sudo apt-get install snmpd sysstat`
##### Backup the Default SNMP Configuration File
`sudo mv /etc/snmp/snmpd.conf  /etc/snmp/snmpd.conf.org`

## Installing Dell OpenManage
>### Install from APT
#### Create the linux.dell.com.sources.list directory for APT to Update From
    sudo echo 'deb http://linux.dell.com/repo/community/ubuntu trusty openmanage/840' | sudo tee -a /etc/apt/sources.list.d/linux.dell.com.sources.list
#### Edit the snmpd Configuration File in the defaults Folder
`sudo nano /etc/default/snmpd`
##### Change the Following
#### From
    # snmpd options (use syslog, close stdin/out/err).
    #SNMPDOPTS='-Lsd -Lf /dev/null -u snmp -g snmp -I -smux -p /var/run/snmpd.pid'
    SNMPDOPTS='-Lsd -Lf /dev/null -u snmp -I -smux -p /var/run/snmpd.pid -c /etc/snmp/snmpd.conf'
#### To
    # snmpd options (use syslog, close stdin/out/err).
    #SNMPDOPTS='-Lsd -Lf /dev/null -u snmp -g snmp -I -smux -p /var/run/snmpd.pid'
    #SNMPDOPTS='-Lsd -Lf /dev/null -u snmp -I -smux -p /var/run/snmpd.pid -c /etc/snmp/snmpd.conf'
    SNMPDOPTS='-Lsd -Lf /dev/null -u snmp -p /var/run/snmpd.pid -c /etc/snmp/snmpd.conf'
#### Edit the Main snmp Configuration File
`sudo nano /etc/snmp/snmpd.conf`
##### Add the Following
    rocommunity    redtail
    syslocation    "Ragingwire Datacenter"
    syscontact     "support@redtailtechnology.com"
    # Allow Systems Management Data Engine SNMP to connect to snmpd using SMUX
    smuxpeer .1.3.6.1.4.1.674.10892.1
#### Add the Repository Key to APT
    gpg --keyserver pool.sks-keyservers.net --recv-key 1285491434D8786F
    gpg -a --export 1285491434D8786F | sudo apt-key add -
#### Update APT one more time
`sudo apt-get update`
#### Install OpenManage through APT
`sudo apt-get install srvadmin-all`
#### Start the dataeng Service
`sudo service dataeng start`
#### Start the Web-Server Connection Service and set to Auto-Start
    sudo service dsm_om_connsvc start
    sudo update-rc.d dsm_om_connsvc enable
#### Restart SNMP
`sudo service snmpd restart`

## Operating System Configuration
>### Enabling Root Login
`sudo nano /etc/ssh/sshd_config`
#### Change the Following
##### From
`PermitRootLogin without-password`
##### To
`PermitRootLogin yes`
### Restart SSH
`sudo service ssh restart`
### Setting up Root Password
`sudo passwd root "root_password"`
### Creating PRTG File Structure and Populating Scripts
    cd /var
    sudo mkdir prtg
    cd prtg
    sudo mkdir scripts
    cd scripts
    sudo scp -r root@Ip_of_server_with_scripts:/var/prtg/scripts/* .