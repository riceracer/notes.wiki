# Debug High IO

Run iostat to see which device is busy (command below shows stats every 1 second for 10,000 times):

    sudo iostat -x 1 10000

Run iotop to see which process is causing the problem:

    sudo iotop

Run this loop to see which process has a 'D' interupt - blocked waiting for IO:

    while true; do date; ps auxf | awk '{if($8=="D") print $0;}'; sleep 1; done

Run hdparm to time cached reads and buffered reads. Cached reads will be much faster.

    sudo hdparm -tT /dev/sda

(Laptop) check APM (Advanced Power Management) features - see man page for hdparm, but it can be used to prevent the drive from spinning down on a power save mode.

    sudo hdparm -B /dev/sda

Use smartctl to print information about the device:

     sudo smartctl -a /dev/sda

Run tests in smartctl

    sudo smartctl -t short /dev/sda

# Networking

## Show ports in use

    sudo lsof -i

## netstat

    sudo netstat -p

* -p - show process id/name for each connection

# Ubuntu / apt package issues

## Fix bad packages

If 

    sudo apt-get install -f

is failing due to broken dependencies and I cannot uninstall the packages using those dependencies through apt, then use dpkg to remove them:

    sudo dpkg -r gdal proj

After that you may be able to then use the package manager and re-install dependencies:

    sudo apt-get update
    sudo apt-get install -f

# Bash

## Shell prompt

in .bashrc or whatever:

```
if [ "$color_prompt" = yes ]; then
    PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '
else
    PS1='${debian_chroot:+($debian_chroot)}\u@\h:\w\$ '
fi
```