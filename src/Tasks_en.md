* ## Part 1. Installing the OS *

- Installed the non-graphical interface

- Determined the Ubuntu version by executing the cat /etc/issue command.

![Version](./images/part1.png)

* ## Part 2. Creating a user *
- In the 1st line of the command, a new user was created
- In the 2nd line of the command, the new user was added to the adm group
- In the 3rd line, a password was set

![add user](./images/part2.png)
### Results of each checked
- 1 for line 1; 2 – 2 for line 2; 3 – 3 for line 3;
- Checked by cat /etc/passwd

![result user](./images/part22.png)

![result user](./images/part23.png)

- New user output of cat /etc/passwd

![result user](./images/part2last.png)

* ## Part 3. OS network configuration *

- Set the machine name as user-1.

![result part31](./images/part31.png)

- Set the time zone to match your current location.

![result part31](./images/part32.png)

- Display the names of the network interfaces using the console command.

![result part31](./images/part34.png)

- Obtain the IP address of the device running from the DHCP server using the console command.

![result part31](./images/part35.png)

> inet 10.0.2.15/24 brd 10.0.2.255 scope global dynamic enp0s3 this part proves that DHCP is present because 10.0.2.15 is getting an ip automatically

- Identify and display the external IP address (ip) of the gateway and the internal IP address of the gateway, also known as the default IP address (gw).

![result part31](./images/part351.png)

> The gateway ip address was obtained using the ip route command, where the default via 10.0.2.2 dev enp0s3 ... is the main (internal) ip address

![result part31](./images/part361.png)

> 217.30.173.218 is the external ip address of the gateway

- Set the static (not obtained from the DHCP server, but manually given) ip, gw, dns settings (use public DNS servers, for example, 1.1.1.1 or 8.8.8.8).

> In Ubuntu, the configuration is done via Netplan, so we can open netplan using the sudo nano /etc/netplan/01-netcfg.yaml
command.

![result part31](./images/part37.png)

> enp0s3 is the interface name of this device

- Restart the virtual machine. Make sure that the static network settings (ip, gw, dns) match those specified in the previous point.

![result part31](./images/part7.png)

* ## Part 4. Updating the OS *

- While the job is running, update the system packages to the latest version.

![result part31](./images/part41.png)

> This command has checked for system package updates and will now update them using the following command: sudo apt upgrade -y

![result part31](./images/part42.png)

- After updating the system packages, if you enter the update command again, a message should appear indicating that there are no updates.

![result part31](./images/part43.png)

* ## Part 5. Using the sudo command *

- Allow the user created in Part 2 to run the sudo command.

![result part31](./images/part52.png)

- Explain the true purpose of the sudo command in your report (you don't need to write about how "magic" this word is).

> The sudo command is an abbreviation for Superuser Do (i.e. "run as superuser"). With this command, a regular user can temporarily execute important commands on the system with administrator rights. For example, sudo is needed to change system settings, install packages, or manage other users. sudo ensures that the user cannot perform important operations without permission to ensure security.

- Change the OS hostname from the user created in Part 2 (using sudo).

![result part31](./images/part53.png)

* ## Part 6. Installing and Configuring the Time Service *

- Configure the automatic time synchronization service.

![result part31](./images/part61.png)

* ## Part 7. Installing and Using Text Editors *

- Install VIM text editors (+ any two of them, NANO, MCEDIT, JOE, etc., depending on your preference)

![result part31](./images/part71.png)

- Using each of the three selected editors, create a test_X.txt file, where X is the name of the editor in which the file was created. Write your nickname in it, close the file and save the changes.

> From the VIM editor

![result part31](./images/part721.png)

> To exit with changes saved, press Esc then :wq and press Enter.

> From the nano editor

![result part31](./images/part73.png)

> To exit with changes saved, press ctrl + o then ctrl + x and press Enter.

> From the joe editor

![result part31](./images/part74.png)

> press ctrl + k + x to exit without saving changes.

- Using each of the three editors selected, open the file for editing, edit the file, change the nickname to "21 School 21", close the file without saving changes.

> From the VIM editor

![result part31](./images/part75.png)

> To exit without saving changes, press Esc then :q! and Enter.

> From the nano editor

![result part31](./images/part76.png)

> To exit without saving changes, press ctrl + x then n.

> From the joe editor

![result part31](./images/part77.png)

> To exit without saving changes, press ctrl + c then y.

- Re-edit the file using each of the three selected editors (according to the previous point), then master the function of searching the contents of the file (words) and replacing the word with any other.

> From VIM

![result part31](./images/part78.png)

> to search Esc -> /norahara to replace Esc -> :%s/norahara/replaced1/g

> from nano

![result part31](./images/part79.png)

> to search ctrl + w -> norahara to replace ctrl + \ -> norahara -> enter -> replaced2

> from joe

![result part31](./images/part710.png)

> to search ctrl + k -> f -> norahara to replace ctrl + k -> f norahara -> R -> replaced 3

* ## Part 8. SSHD service installation and basic configuration *

- Install the SSHd service.

![result part31](./images/part8.png)

- Add service autostart at system boot.

![result part31](./images/part81.png)

- Configure the SSHd service to port 2022.

![result part31](./images/part8l.png)

- Use the ps command to show the existence of the sshd process. To do this, the team must select the appropriate keys.

![result part31](./images/part83.png)

> where ps - displays a list of currently running processes aux - lists all users in full format | grep sshd filters the sshd service

- Restart the system..

> install netstat
![result part31](./images/part84.png)

> issue the netstat -tan command
tcp 0 0 0.0.0.0:2022 0.0.0.0:* LISTEN
![result part31](./images/part86.png)

> the t command means that this is according to the TCP protocol a means "all" and n calls the ip in the form of a number
> IP 0.0.0.0 — this means all available network interfaces (LAN, Wi-Fi, Loopback, ...)

* ## Part 9. Installing and using top, htop utilities *

- install and run op, htop.
To run the top command, determine and write the following in the report:
1. uptime,
2. number of authorized users,
3. average system load,
4. total number of processes,
5. cpu load,
6. memory load,
7. pid of the process that occupies the most memory,
8. pid of the process that takes the most processor time.

![result part31](./images/part92.png) 

1. up 33 min 
2. user 1 
3. load average 0...0 
4. task 158 
5. %cpu 
6. MIB mem 23111.6 
7. PID 1 : ![result part31](./images/part93.png) %MEM =0.1 
8. PID 1491 : ![result part31](./images/part94.png) %CPU =0.3 

- put a screenshot of the htop command output in the report: 
1. Sorted by PID, PERCENT_CPU, PERCENT_MEM, TIME; 

![result part31](./images/part96.png)

![result part31](./images/part97.png)

![result part31](./images/part98.png)

![result part31](./images/part99.png)

2. filtered for sshd process;

![result part31](./images/part910.png)

3. with syslog process found using search;

![result part31](./images/part911.png)

4. with added hostname, time and uptime output.

![result part31](./images/htop.png)

* ## Part 10. Using the fdisk Utility *

- Run the fdisk -l command.

![result part31](./images/part10.png)
> In the report, write down the name of the hard disk, its size and number of sectors, as well as the swap size.
Hard disk name: /dev/sda
Disk size: 64 GiB
Number of sectors: 125829120
Swap size: 6.5 gb
![result part31](./images/part101.png)

* ## Using the df Utility *

- Run the df command
In the report, for the root partition (/), write:
1. partition size, 29,751,268 KB ≈ 28.38 GiB
2. used space, 9,452,112 KB ≈ 9.01 GiB
3. free space, 18,762,544 KB ≈ 17.89 GiB
4. usage percentage 34 %
5. Determine the unit of measurement in the output and write it in the report.
![result part31](./images/part11.png)
- df - with th

1. partition size, 29g
2. used space size, 9.1G
3. free space size, 18G
4. usage percentage 34%
5. Determine the unit of measurement in the output and write it to the report.
![result part31](./images/part111.png)

* ## Part 12. Using the du utility *

- Print the size of the /home, /var, /var/log folders (in bytes, in human-readable form).

![result part31](./images/part123.png)

- Print the size of all the contents of /var/log (using * for each placed item, not the total).

![result part31](./images/part121.png)

* ## Part 13. Installing and using ncdu utilities *

- Output the size of the /home, /var, /var/log folders.

![result part31](./images/part123.png)

> Command for /var/log -> sudo ncdu /var/log

![result part31](./images/part130.png)

> Command for /var -> sudo ncdu /var

![result part31](./images/part131.png)

> Command for /home -> sudo ncdu /home

![result part31](./images/part132.png)

* ## Part 14. Working with system logs *

-Open for viewing:

1. /var/log/dmesg
2. /var/log/syslog
3. /var/log/auth.log
>Write the last successful authorization time, username, and login method in the report.
![result part31](./images/part141.png)
* ## Part 15. Using the CRON Scheduler *
>In Ubuntu, cron is a time-based job scheduler. It allows users to schedule commands or scripts to run automatically at specific intervals, such as daily, weekly, or monthly. These scheduled tasks are called cron jobs and are defined in a crontab file. Cron is a basic tool for automating system maintenance, backups, and other repetitive tasks.

- Use the job scheduler to run a runtime command every 2 minutes.

![result part31](./images/part152.png)

>Show the list of current tasks for CRON.

![result part31](./images/part151.png)

>Delete all tasks from the job scheduler.

![result part31](./images/part153.png)