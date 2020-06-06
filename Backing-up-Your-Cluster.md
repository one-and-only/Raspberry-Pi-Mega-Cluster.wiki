![Raspberry Pi Logo](https://github.com/Antonios-P/Raspberry-Pi-Mega-Cluster/raw/master/resources/README/pi-logo.png)

Let's assume that the destination for the backups will be the backup server that we had defined in the Backup Server page in the code portion of this repo. Let's also assume that this computer will have a hostname of ```backup-server``` and an IP Address of ```192.168.1.2```. This is all in theory and your IP and hostname will most likely be different that what is outlined in this tutorial. This page will show you how to setup Samba file sharing on the backup server and teach you how to backup to the given Samba share.

<h1 align="center">Setting up Samba</h1>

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

<h1 align="center">Backing up Your Cluster</h1>

There are a few ways you could achieve this. In my opinion, the easiest and most convenient way is to use ```rsync```. ***The basic syntax of rsync is as follows:***

```
rsync options source destination
```
---

***Some common options used with rsync commands:***

* -v : verbose
* -r : copies data recursively (but don’t preserve timestamps and permission while transferring data
* -a : archive mode, archive mode allows copying files recursively and it also preserves symbolic links, file permissions, user & group ownerships and timestamps
* -z : compress file data
* -h : human-readable, output numbers in a human-readable format

---

***Install*** ```rsync``` ***in your Linux machine:***

```
# yum install rsync (On Red Hat based systems)
# apt-get install rsync (On Debian based systems)
% brew install rsync (On Mac OS X based systems)
```

---

***Initiating File Transfer with*** ```rsync```

For this, we will assume that the user on the Compute Modules will be ```ubuntu```, the Samba share that we set up above will be used, and the IP address ranges of the Compute Modules will be ```192.168.1.2```-```192.168.15.208```(That is a range of 4032 compute modules).

***Using the below commands, we can complete our task of backing up the Compute Modules automatically with just one command:***

```
rsync -ahvz --compress-level=9 --bwlimit=18750 --progress ubuntu@192.168.1.2:192.168.15.208 \\backup-server\backup
```

the ```-ahvz``` part of the command tells ```rsync``` to do the transfer in archive mode which preserves the file tree and all permissions (```a```), have it be in a human-readable format (```h```), enable verbose mode (```v```), and compress the file data. (```z```). ```--compress-level=9``` tells ```rsync``` to reduce the file size as much as possible during compression. This takes longer than the default value of ```6``` which is a nice compromise between speed and file size. I personally like the smallest file sizes no matter how long it takes. ```--progress``` shows the progress of the file transfer, as the name implies. The IP ranges in the command point to the source files and the second network location separated by a space after the IP ranges points to the destination. In order for the network to be mostly unresponsive due to network traffic, ```--bwlimit=18750``` was used to limit the bandwidth to 150 Mbps, which is around 15% of the network capacity. Change this to suit your needs. NOTE that the ```bwlimit``` value is measured in KB (Kilobytes) per second. Use an online converter to turn that into Mb (Megabits) per second.

**NOTE: The IP address range thing that you see in the command is something that I thought of which may or may not work. Normally, you would specify multiple sources with spaces (I think) instead of giving a range. I would recommend doing a dry-run of the command BEFORE committing. this can be achieved with the** ```--dry-run``` **option**.