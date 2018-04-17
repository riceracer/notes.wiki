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

## Dig to find ip address for hostname

    dig +short www.google.com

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
# set a fancy prompt (non-color, unless we know we "want" color)
case "$TERM" in
    xterm-color|*-256color) color_prompt=yes;;
esac

# uncomment for a colored prompt, if the terminal has the capability; turned
# off by default to not distract the user: the focus in a terminal window
# should be on the output of commands, not on the prompt
#force_color_prompt=yes

if [ -n "$force_color_prompt" ]; then
    if [ -x /usr/bin/tput ] && tput setaf 1 >&/dev/null; then
        # We have color support; assume it's compliant with Ecma-48
        # (ISO/IEC-6429). (Lack of such support is extremely rare, and such
        # a case would tend to support setf rather than setaf.)
        color_prompt=yes
    else
        color_prompt=
    fi
fi
    
if [ "$color_prompt" = yes ]; then
    PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '
else
    PS1='${debian_chroot:+($debian_chroot)}\u@\h:\w\$ '
fi

# enable color support of ls and also add handy aliases
if [ -x /usr/bin/dircolors ]; then
    test -r ~/.dircolors && eval "$(dircolors -b ~/.dircolors)" || eval "$(dircolors -b)"
    alias ls='ls --color=auto'
    alias grep='grep --color=auto'
    alias fgrep='fgrep --color=auto'
    alias egrep='egrep --color=auto'
fi

```

## Epoch timestamp to human date

    date -d @1499568328

## Loop through series of dates

```
DATE=2017-01-01
ENDDATE=2018-01-01
while [ "$DATE" != "$ENDDATE" ]; do 
  echo $DATE
  DATE=$(date -I -d "$DATE + 1 day")
done
```

# Grep

## Count all instances (multiple per line)

    grep -o string filename

## Count instances per line, sort by counts

single file:

    grep -on searchterm file | cut -d: -f1 | uniq -c | sort -n

many files:

    grep -on searchterm files* | cut -d: -f1,2 | uniq -c | sort -n

# Rename file

Rename a group of files via a regex, e.g. to remove a common prefix:

    rename 's/someprefixtoremove//' *.csv

# Sysdig

Capture and analyze kernel events - can be used to make pretty spectograms to plot performance issues.

    sudo apt-get install sysdig

Capture events:

    sudo sysdig -w trace.scap

Capture for specific container:

   sudo sysdig -w container.scap container.name=docker_container_name

Spectrogram!

    sudo sysdig -r trace.scap -c spectrogram evt.type=writev
    sudo sysdig -r trace.scap -c spectrogram evt.type=write
    sudo sysdig -r trace.scap -c spectrogram evt.type=lstat

Show top calls by time

```
sudo sysdig -r trace.scap -c topscalls_time

Time                Syscall             
--------------------------------------------------------------------------------
113.86s             futex
49.48s              epoll_wait
39.03s              poll
...
```

Top calls by count

```
sudo sysdig -r trace.scap -c topscalls
# Calls             Syscall             
--------------------------------------------------------------------------------
65924               ioctl
37238               recvmsg
28430               gettid
...
```

Many, many more examples here:
* https://github.com/draios/sysdig/wiki/sysdig-examples