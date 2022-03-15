# network monitoring tools 

# HTOP
**Htop is an interactive system monitor, process viewer, and process manager designed for Unix systems. Originally designed as an alternative to the Unix program top, it provides much of the same functionality as top, but offers much greater flexibility over how system processes can be viewed.**

**Unlike top, htop provides the full list of running processes instead of the top resource-consuming ones. Htop can display processes as a tree and uses color to provide resource-usage statistics.**

`htop`

`top`

# vmstat

**The vmstat command (short for virtual memory statistics) is a built-in monitoring utility in Linux. The command is used to obtain information about memory, system processes, paging, interrupts, block I/O, disk, and CPU scheduling. Users can observe system activity virtually in real-time by specifying a sampling period.**

**The command helps you identify performance bottlenecks and diagnose problems in your system.**

`vmstat`

# free
**In Linux systems, you can use the free command to get a detailed report on the system’s memory usage.**

**The free command provides information about the total amount of the physical and swap memory, as well as the free and used memory.**

`free`

# iostat
**the iostat command is used for monitoring system input/output device loading by observing the time the devices are active in relation to their average transfer rates. The iostat command generates reports that can be used to change system configuration to better balance the input/output load between physical disks.**

`iostat`

# netstat
**Netstat is a command line utility for Linux that prints network connections, routing tables, interface statistics, masquerade connections, and multicast memberships. Netstat can be used to diagnose network issues and service problems.**

`netstat`

# iotop

**Iotop is an open source and free utility similar to top command, that provides an easy way to monitor Linux Disk I/O usage details and prints a table of existing I/O utilization by process or threads on the systems.**

`iotop`

# atop

**atop is an ASCII full-screen interactive performance monitor which is kind of similar to the top command to view the load over a Linux system. The job of the most critical hardware resources (from a performance point of view) at the system level, i.e. CPU, memory, disk, and network can be seen.**

`atop`

# nmon

**Nmon is a fully interactive performance monitoring command-line utility tool for Linux. It is a benchmark tool that displays performance about the CPU, MEMORY, NETWORK, DISKS, FILE SYSTEM, NFS, TOP PROCESSES, RESOURCES, AND POWER MICRO-PARTITION.**

`nmon`

# iftop

**iftop is a free software command-line system monitor tool that produces a frequently updated list of network connections.[2] By default, the connections are ordered by bandwidth usage, with only the "top" bandwidth consumers shown.**

`sudo iftop`

# ss

**ss command is a tool that is used for displaying network socket related information on a Linux system. The tool displays more detailed information that the netstat command which is used for displaying active socket connections.**

`sudo ss`

# ifconfig

**You can use the ifconfig command to assign an address to a network interface and to configure or display the current network interface configuration information. The ifconfig command must be used at system startup to define the network address of each interface present on a system.**

`ifconfig`

# iwconfig

**iwconfig is similar to ifconfig, but is dedicated to wireless networking interfaces. It is used to set the parameters of the network interface which are specific to the wireless operation (eg. frequency, SSID).**

`iwconfig`

# clamav

**Clam AntiVirus is a free, open-source, cross-platfom antimalware toolkit able to detect many types of malware, including viruses. It was developed for Unix and has third party versions available for AIX, BSD, HP-UX, Linux, macOS, OpenVMS, OSF and Solaris.**

### To Scan A File
`clamscan path/to/file`

### Scan all files recursively in a specific directory
`clamscan -r path/to/directory`

### start gui
`clamtk`

# find dup files

**Rdfind is a command line tool that finds duplicate files. It is useful for compressing backup directories or just finding duplicate files.**

`rdfind /home/user`

### replace them with hard links.
`sudo rdfind -makehardlinks true /home/`

### Delete the duplicates 
`sudo rdfind -deleteduplicates true /home/`
### delete empty files
`sudo find . -type f -empty -print -delete`

# vtop

**A graphical activity monitor for the command line.**

`vtop`


# bashtop

**Resource monitor that shows usage and stats for processor, memory, disks, network and processes.**

`bashtop`

# pydf
**To View Drive Infomation**

`pydf`

# speedtest

**test network speed**

`speedtest`

# ncdu
**The NCurses Disk Usage (ncdu) tool provides similar results to du but in a curses-based, interactive interface that focuses on the directories that consume most of your disk space.**

`ncdu `