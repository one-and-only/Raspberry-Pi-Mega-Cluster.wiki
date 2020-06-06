![Raspberry Pi Logo](https://github.com/Antonios-P/Raspberry-Pi-Mega-Cluster/raw/master/resources/README/pi-logo.png)

Let's assume that the destination for the backups will be the backup server that we had defined in the Backup Server page in the code portion of this repo. Let's also assume that this computer will have a hostname of ```backup-server``` and an IP Address of ```192.168.1.2```. This is all in theory and your IP and hostname will most likely be different that what is outlined in this tutorial. This page will show you how to setup Samba file sharing on the backup server and teach you how to backup to the given Samba share.

<h2 align="center">Setting up Samba</h2>

***To setup Samba on Ubuntu Server, follow the following steps. Please note that this guide was made for an older version of Ubuntu Server, but the process has not changed at the time of writing. The current latest version of Ubuntu Server is 20.04 LTS:***

1. This should install Samba if you don't already have it: ```sudo apt-get install samba```
1. Now you should have the file ```/etc/samba/smb.conf```, so edit this and add these lines to the end:
   ```
   [backup]
   path = /home/username/backup
   browsable =yes
   writable = yes
   guest ok = yes
   read only = no
   ```
1. Now allow ```smbd``` to read the new configuration by running this command: ```sudo service smbd reload```
1. Finally, make sure ```/home/username/backup``` exists and is readable and writeable by everyone:
   ```
   mkdir /home/username/backup
   chmod a+rwx /home/username/backup
   ```

You should now have a working share. If the IP address of your server is ```192.168.1.2``` you could visit ```\\192.168.1.2\backup``` using the IP or ```\\backup-server\backup``` using the hostname from Explorer and see the directory and read and write files.

Note that there is no security here. Anyone on your LAN can access your files. But this should get you started.