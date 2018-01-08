# HaProxy Upgrade with SSL Install Guide
## Install HaProxy Desired Version through APT
>### Install the necessary dependencies from APT
`sudo apt-get install make build-essential libcurl4-openssl-dev`
### Download the tarball installation file
`sudo wget http://www.haproxy.org/download/1.7/src/haproxy-1.7.8.tar.gz`
### Unpackage the .tar.gz File
`sudo tar -xf haproxy-1.7.8.tar.gz`
### Install HaProxy with the Following set of Commands
    cd haproxy-1.7.8
    sudo make TARGET=linux2628 USE_OPENSSL=1 USE_ZLIB=1
    sudo apt-get install haproxy
    sudo apt-get remove haproxy
    sudo make install

## Edit the HaProxy Configuration file in /etc/defaults
>`sudo nano /etc/default/haproxy`
### Change the Following
    enabled = 1

## Edit the HaProxy init script
>`sudo nano /etc/init.d/haproxy`
### Change the Following
    haproxy=/usr/local/sbin/haproxy

## Check HaProxy Version
>`haproxy -v`

## Check to see if the HaProxy Configuration file is Valid
>`haproxy -c -f /etc/haproxy/haproxy.cfg`

## Changes in HaProxy 1.7
### Bind Stats Page IP
#### Change the following
    listen stats :7777
     stats enable
     stats uri /
     option httpclose
     stats admin if TRUE
     stats auth admin:20Red7@il03
#### To
    listen stats
     bind :7777
     stats enable
     stats uri /
     option httpclose
     stats admin if TRUE
     stats auth admin:20Red7@il03

### Deprecated Command: appsession
#### Remove all lines with appsession, current Redtail setup no longer uses sticky sessions which were what appsession controlled.
### Parameter Change: 'ssl-default-bind-ciphers'
#### ssl-default-server-options is on the same line as ssl-default-bind-ciphers but needs to line separated