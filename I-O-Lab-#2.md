Summary


We attempted to gain experience with examining the I/O properties of devices in Linux. We implemented some “sudo” commands such as “sudo apt install htop iotop” to gain access to the various computer I/O ports and topographies. Again, we need to use the “sudo” command to use the I/O monitoring feature (“sudo iotop”) and now we are able to determine which users are impacting I/O performance and by how much. We looked over general I/O statistics using “sudo iostat” and examined the following information:

- %user (shows the percentage of CPU being utilized while executing at the user level) 

- %nice (shows the percentage of CPU utilization that occurred while executing at the user level with a nice priority)

- %system (shows the percentage of CPU utilization that occurred while executing at the system (kernel) level.)

- %iowait (shows the percentage of the time that the CPU or CPUs were idle during which the system had an outstanding disk I/O request.)

- %steal (shows the percentage of time being spent in involuntary wait by the virtual CPU or CPUs while the hypervisor (VMM) was servicing by another virtual processor.)

- %idle (shows the percentage of time that the CPU or CPUs were idle and the system did not have an outstanding disk I/O request.)


The second section of the output contains device utilization report:

- device (the device/partition name is listed in /dev directory.)

- tps (the number of transfers per second that were issued to the device. Higher tps means the processor is busier.)

- Blk_read/s (shows the amount of data read from the device expressed in a number of blocks (kilobytes, megabytes) per second.)

- Blk_wrtn/s (the amount of data written to the device expressed in a number of blocks (kilobytes, megabytes) per second.)

- Blk_read (shows the total number of blocks read.)

- Blk_wrtn (shows the total number of blocks written.)


We also used “sudo apt install ioping” and “ioping -c 12 .” in order to test the hard drive I/O performance from the current directory.


We also installed sysbench using “sudo apt install sysbench” to test the memory and determine latency. 

_________________________________________________________________________________________________________________________________________________

Reflection and explain how each test might help troubleshoot system performance:


These tools are very useful for troubleshooting system performance to determine if a computer component is malfunctioning and causing the system to slow down dramatically. It could also be used to determine if something is being overused by an application or even malware. 


