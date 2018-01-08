# Encrypting a Secondary Partition /w Decryption on Boot

## Install Encryption Technology from Apt
`sudo apt-get install cryptsetup`

## Setup the Secondary Partition
### Create Partition using fdisk
`sudo fdisk /dev/sdb`
#### Select the following options
##### n - New Partition
##### 1 - Partition Number
##### p - Primary Partition
##### Select all Remaining Defaults
##### w - write changes
### Encrypt the Partition
`sudo cryptsetup --verify-passphrase luksFormat /dev/sdb1 -c aes -s 256 -h sha256`
#### Type "YES", all capitols to verify
#### Enter in the encryption passphrase
### Open the newly created LUKS Container
`sudo cryptsetup luksOpen /dev/sdb1 container_name`
### Create a File System in the Container
`sudo mkfs.ext4 /dev/mapper/container_name`
### Create the Mount Point
`sudo mkdir /mnt/container_name`
### Mount the new Filesystem
`sudo mount /dev/mapper/container_name /mnt/container_name`
### Create a keyfile for Decryption
`sudo dd if=/dev/urandom of=/root/keyfile bs=1024 count=4`
### Apply root privileges to Keyfile
`sudo chmod 0400 /root/keyfile`
### Add the key to the LUKS Key-ring
`sudo cryptsetup luksAddKey /dev/sdb1 /root/keyfile`

## Edit the Necessary Config Files
### LUKS Library
`sudo nano /etc/crypttab`
#### Add the Following Line
`container_name /dev/sdb1       /root/keyfile   luks`

### Mounting Directory
`sudo nano /etc/fstab`
#### Add the Following Line
`/dev/mapper/container_name     /mnt/container_name    ext4    defaults        0       2`

## Reboot to see if the LUKS container fully decrypts and mounts.
## Failure will hang in boot!!