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

There are a few ways you could achieve this. In my opinion, the easiest and most convenient way is to use ```dd```. ***The basic syntax of ```dd``` is as follows:***

```
dd [OPERAND]... or dd OPTION
```
---

***All command line options associated with ```dd```:***
```
      bs=BYTES
              read and write up to BYTES bytes at a time (default: 512);
              overrides ibs and obs

       cbs=BYTES
              convert BYTES bytes at a time

       conv=CONVS
              convert the file as per the comma separated symbol list

       count=N
              copy only N input blocks

       ibs=BYTES
              read up to BYTES bytes at a time (default: 512)

       if=FILE
              read from FILE instead of stdin

       iflag=FLAGS
              read as per the comma separated symbol list

       obs=BYTES
              write BYTES bytes at a time (default: 512)

       of=FILE
              write to FILE instead of stdout

       oflag=FLAGS
              write as per the comma separated symbol list

       seek=N skip N obs-sized blocks at start of output

       skip=N skip N ibs-sized blocks at start of input

       status=LEVEL
              The LEVEL of information to print to stderr; 'none' suppresses
              everything but error messages, 'noxfer' suppresses the final
              transfer statistics, 'progress' shows periodic transfer
              statistics

       N and BYTES may be followed by the following multiplicative suffixes:
       c=1, w=2, b=512, kB=1000, K=1024, MB=1000*1000, M=1024*1024, xM=M,
       GB=1000*1000*1000, G=1024*1024*1024, and so on for T, P, E, Z, Y.
       Binary prefixes can be used, too: KiB=K, MiB=M, and so on.

       Each CONV symbol may be:

       ascii  from EBCDIC to ASCII

       ebcdic from ASCII to EBCDIC

       ibm    from ASCII to alternate EBCDIC

       block  pad newline-terminated records with spaces to cbs-size

       unblock
              replace trailing spaces in cbs-size records with newline

       lcase  change upper case to lower case

       ucase  change lower case to upper case

       sparse try to seek rather than write all-NUL output blocks

       swab   swap every pair of input bytes

       sync   pad every input block with NULs to ibs-size; when used with
              block or unblock, pad with spaces rather than NULs

       excl   fail if the output file already exists

       nocreat
              do not create the output file

       notrunc
              do not truncate the output file

       noerror
              continue after read errors

       fdatasync
              physically write output file data before finishing

       fsync  likewise, but also write metadata

       Each FLAG symbol may be:

       append append mode (makes sense only for output; conv=notrunc
              suggested)

       direct use direct I/O for data

       directory
              fail unless a directory

       dsync  use synchronized I/O for data

       sync   likewise, but also for metadata

       fullblock
              accumulate full blocks of input (iflag only)

       nonblock
              use non-blocking I/O

       noatime
              do not update access time

       nocache
              Request to drop cache.  See also oflag=sync

       noctty do not assign controlling terminal from file

       nofollow
              do not follow symlinks

       count_bytes
              treat 'count=N' as a byte count (iflag only)

       skip_bytes
              treat 'skip=N' as a byte count (iflag only)

       seek_bytes
              treat 'seek=N' as a byte count (oflag only)

       Sending a USR1 signal to a running 'dd' process makes it print I/O
       statistics to standard error and then resume copying.

       Options are:

       --help display this help and exit

       --version
              output version information and exit
```
---

***Install*** ```dd``` ***in your Linux machine:***

Just kidding! This should be preinstalled with most, if not all, linux distributions.
---

***Initiating File Transfer with*** ```dd```:

For this, we will assume that the user on the Compute Modules will be ```ubuntu```, the Samba share that we set up above will be used, and the IP address ranges of the Compute Modules will be ```192.168.1.2```-```192.168.15.208```(That is a range of 4032 compute modules).

***Using the below commands, we can complete our task of backing up the Compute Modules automatically with just one file called ```backup.sh```:***

```
#!/bin/bash

number=1
ipp=1
ips=2
########retrieve the data from each compute module##########################################################################################################
while ((number<=4032))
do
  if ((number>=4000))
  then
    ssh ubuntu@192.168."${ipp}"."${ips}" "sudo dd if=/dev/mmcblk0" | dd of=dd/"${number}".img status=progress &\
  
    ((number=number+1))
    ((ips=ips+1))
  
    echo starting data transer for worker-"${number}"
    ssh ubuntu@192.168."${ipp}"."${ips}" "sudo dd if=/dev/mmcblk0" | dd of=dd/"${number}".img status=progress &
  
    ((number=number+1))
    ((ips=ips+1))
  else
    echo starting data transer for worker-"${number}"
    ssh ubuntu@192.168."${ipp}"."${ips}" "sudo dd if=/dev/mmcblk0" | dd of=dd/"${number}".img status=progress &\
  
    ((number=number+1))
    ((ips=ips+1))
  
    echo starting data transer for worker-"${number}"
    ssh ubuntu@192.168."${ipp}"."${ips}" "sudo dd if=/dev/mmcblk0" | dd of=dd/"${number}".img status=progress &
  
    ((number=number+1))
    ((ips=ips+1))
  
    echo starting data transer for worker-"${number}"
    ssh ubuntu@192.168."${ipp}"."${ips}" "sudo dd if=/dev/mmcblk0" | dd of=dd/"${number}".img status=progress &
  
    ((number=number+1))
    ((ips=ips+1))
  
    echo starting data transer for worker-"${number}"
    ssh ubuntu@192.168."${ipp}"."${ips}" "sudo dd if=/dev/mmcblk0" | dd of=dd/"${number}".img status=progress &

    ((number=number+1))
    ((ips=ips+1))
  
    echo starting data transer for worker-"${number}"
    ssh ubuntu@192.168."${ipp}"."${ips}" "sudo dd if=/dev/mmcblk0" | dd of=dd/"${number}".img status=progress &
  
    wait
    echo finished data transfer for workers 1-"${number}"
  fi
  
  ((ips=ips+1))

  if ((ips==256)); then
    ((ipp=ipp+1))
    ips=0
  fi
  ((number=number+1))
done
##########################################################################################################################################################

number=1
cd dd || exit

######Shrink the image################################################################################################################
while ((number<=4032))
do
    LOOPDEVICE=$(sudo losetup -f) #stores a free loop device to use
    sudo losetup "${LOOPDEVICE}" "${number}".img #creates the loop device
    sudo partprobe "${LOOPDEVICE}" #enable accessing of partitions inside the loop
    sudo e2fsck -f "${LOOPDEVICE}"p2 #note to self: this may not be necessary after the error fix.
    sudo resize2fs -M -p "${LOOPDEVICE}"p2
    BLOCKCOUNT=$(sudo tune2fs -l "${LOOPDEVICE}"p2 | sed -n 's/.*Block count://p')
    BLOCKSIZE=$(sudo tune2fs -l "${LOOPDEVICE}"p2 | sed -n 's/.*Block size://p')
    ((totalsize=BLOCKCOUNT*BLOCKSIZE))
    sudo parted "${LOOPDEVICE}" resizepart 2 "${totalsize}"B
    size1=$(sudo blockdev --getsize64 "${LOOPDEVICE}"p1) #queries and stores the size of the first partition for use in truncating
    size2=$(sudo blockdev --getsize64 "${LOOPDEVICE}"p2) #queries and stores the size of the second partition for use in truncating
    ((size=size1+size2))
    sudo losetup -d "${LOOPDEVICE}" #removes the loop. no longer needed.
    truncate --size="${size}" "${number}".img #shaves the img file to its bare minimum
    echo Finished resizing disk image for worker-"${number}"
    
    ((number=number+1))
done
#######################################################################################################################################

number=1
cd ~/Desktop/ || exit
######Compress the image###################################################################
while ((number<=4032))
do
  echo compressing the image of worker-"${number}" with gzip and compression level 9
  NOW=$(date +"%m-%d-%Y")
  xz -0cv --threads=0 dd/"${number}".img > ~/Desktop/Compressed/"${number}"_"${NOW}".img.xz 
  echo Compressed image file for worker-"${number}"
  ((number=number+1))
done
###########################################################################################
echo Backup has completed successfully. You can find the compressed image files at ~/Desktop/Compressed.
```

You still will need to attend this code in order for it to finish, mainly during the filesystem check. I will implement a way around that eventually, just know that my main effort is going to be elsewhere in the project. If you find a way around it before I do, please submit it through a pull request. make sure to open up and issue with the finished code (the whole file including the change). I'll check it out and merge code.