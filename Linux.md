# Debug High IO

Run iostat to see which device is busy (command below shows stats every 1 second for 10,000 times):

    sudo iostat -x 1 10000

Run iotop to see which process is causing the problem:

    sudo iotop

Run this loop to see which process has a 'D' interupt - blocked waiting for IO:

    while true; do date; ps auxf | awk '{if($8=="D") print $0;}'; sleep 1; done

Run hdparm to time cached reads and buffered reads. Cached reads will be much faster.

    sudo hdparm -tT /dev/sda

