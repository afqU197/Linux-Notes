# Linux

[**Linux 100**](about:blank#linux-100)

> What is Linux?
> 
> 
> [Kali Linux 2](about:blank#kali-linux)
> 
> [Linux Sudo (Super User Do) 3](about:blank#linux-sudo-super-user-do)
> 
> [Linux Navigating the File System Commands 3](about:blank#linux-navigating-the-file-system-commands)
> 
> [Users and Privileges 6](about:blank#users-and-privileges)
> 
> [Common Network Commands 9](about:blank#common-network-commands)
> 
> [Viewing Creating and Editing Files 10](about:blank#viewing-creating-and-editing-files)
> 
> [Starting and Stopping Services 11](about:blank#starting-and-stopping-services)
> 
> [Installing and Updating Tools 12](about:blank#installing-and-updating-tools)
> 
> [Scripting with Bash 13](about:blank#scripting-with-bash)
> 
> [1. Shebang Line 14](about:blank#shebang-line)
> 
> [2. Check for Missing Argument 14](about:blank#check-for-missing-argument)
> 
> [3. Else Clause for IP Sweep 14](about:blank#else-clause-for-ip-sweep)
> 
> [4. Ping Each Address 14](about:blank#ping-each-address)
> 
> [5. End the Conditional Block 14](about:blank#end-the-conditional-block)
> 
> [What It Does 15](about:blank#what-it-does)
> 
> [Example Usage 15](about:blank#example-usage)
> 
> [Output Example 15](about:blank#output-example)
> 
> [Potential Issues 15](about:blank#potential-issues)
> 

[**Linux 101 15**](about:blank#linux-101)

> Introduction to the Command Line 15
> 
> 
> [Files and the filesystem 16](about:blank#files-and-the-filesystem)
> 
> [Hierarchy Standard 16](about:blank#hierarchy-standard)
> 
> [Devices, Partitions, and Mounting 17](about:blank#devices-partitions-and-mounting)
> 
> [Absolute and Relative Paths 17](about:blank#absolute-and-relative-paths)
> 
> [Working With Files and Directories 17](about:blank#working-with-files-and-directories)
> 
> [Spaces in Paths and Filenames 18](about:blank#spaces-in-paths-and-filenames)
> 
> [File and Path Expansion 18](about:blank#file-and-path-expansion)
> 
> [Compressing and Archiving Files 18](about:blank#compressing-and-archiving-files)
> 
> [User and Groups 18](about:blank#user-and-groups)
> 
> [Working with users and groups 18](about:blank#working-with-users-and-groups)
> 
> [Installing Software 19](about:blank#installing-software)
> 
> [Linux Package Management Debian Systems 19](about:blank#linux-package-management-debian-systems)
> 
> [Manually Installing Software 19](about:blank#manually-installing-software)
> 
> [Shells 19](about:blank#shells)
> 
> [Common Command Line Shells 19](about:blank#common-command-line-shells)
> 
> [Environment Variables 19](about:blank#environment-variables)
> 
> [Startup Files 19](about:blank#startup-files)
> 
> [Redirecting Input and Output 20](about:blank#redirecting-input-and-output)
> 
> [Pipes 20](about:blank#pipes)
> 
> [Command History 20](about:blank#command-history)
> 
> [Command Substitution 20](about:blank#command-substitution)
> 
> [More Utilities 20](about:blank#more-utilities)
> 
> [Searching and Processing Text 20](about:blank#searching-and-processing-text)
> 
> [Manipulating Text 20](about:blank#manipulating-text)
> 
> [Networking 20](about:blank#networking)
> 
> [File Transfer Utilities 21](about:blank#file-transfer-utilities)
> 
> [Converting Text Files 21](about:blank#converting-text-files)
> 
> [Text Editors 21](about:blank#text-editors)
> 
> [Nano 21](about:blank#nano)
> 
> [Vim 21](about:blank#vim)
> 
> [Process Management 21](about:blank#process-management)
> 
> [Process Information 21](about:blank#process-information)
> 
> [Foreground and Background Processes 21](about:blank#foreground-and-background-processes)
> 
> [Managing Processes 22](about:blank#managing-processes)
> 
> [Scheduling Processes with Crontab and Init.d 22](about:blank#scheduling-processes-with-crontab-and-init.d)
> 

# Linux 100

## What is Linux?

Open Source OS, that serves as the foundation for various distros.

![](Linux/image6.png)

Why learn linux?

Industry Standard, Career Opportunities, Security and Stability, Customizable and efficient

### Kali Linux

Kali Linux is a specialized Linux distribution designed for digital forensics, penetration testing, and ethical hacking purposes. It is a powerful and widely used operating system used by cybersecurity professionals, researchers, and enthusiasts.

Kali Linux is based on Debian Linux. It provides a comprehensive set of pre-installed tools and software packages specifically tailored for various security testing and hacking purposes.

The main goal of Kali Linux is to provide a robust and all-in-one platform for performing security assessments, vulnerability analysis, network scanning, password cracking, wireless security testing, and much more. It includes tools for web application testing, reverse engineering, exploit development, and secure communication as well.

Kali Linux is designed with security in mind and comes with features like full disk encryption, secure shell access, and regular updates to ensure a secure and up-to-date environment for its users.

While Kali Linux is a powerful tool for security professionals, it is important to use it responsibly and within legal boundaries. Ethical hacking and security testing should always be performed with proper authorization and adherence to applicable laws and regulations.

## Linux Sudo (Super User Do)

The sudo command in Linux allows a user with appropriate privileges to execute commands as a superuser or another user. It is commonly used to perform administrative tasks that require elevated privileges. Here's an example of how sudo is used:

Let's say you want to install a software package using the apt package manager, but it requires administrative privileges. You can use sudo to execute the apt command with elevated privileges. Here's the command:

sudo apt install <package_name>

For instance, if you want to install the package named "nginx" on an Ubuntu system, you can use the following command:

sudo apt install nginx

After running this command, you will be prompted to enter your password. Once you provide the correct password, the command will be executed with superuser privileges, allowing you to install the "nginx" package on the system.

Please note that the availability and configuration of sudo can vary depending on the Linux distribution and the user's privileges. Additionally, the sudo command can be used for various other administrative tasks, such as editing system files, managing services, and executing critical commands.

sudo su - to switch to root user on the specified terminal session.

## Linux Navigating the File System Commands

Here are explanations and examples of the commands mentioned in this video:

pwd (Print Working Directory):

- Explanation: Displays the current working directory.
- Example: Running pwd in the terminal would show the absolute path of the current directory, such as "/home/user/documents".

cd (Change Directory):

- Explanation: Allows you to change the current working directory.
- Example: Running cd /home/user/documents would change the directory to "/home/user/documents".

cd .. (Change to Parent Directory):

- Explanation: Moves up one level in the directory hierarchy.
- Example: Running cd .. in "/home/user/documents" would move to the "/home/user" directory.

ls (List Directory Contents):

- Explanation: Lists the files and directories in the current directory.
- Example: Running ls would display the files and directories in the current directory.

ls -la (List Detailed Directory Contents):

- Explanation: Lists detailed information about files and directories, including hidden files.
- Example: Running ls -la would display a detailed list of files and directories, including hidden files, in the current directory.

mkdir (Make Directory):

- Explanation: Creates a new directory.
- Example: Running mkdir new_folder would create a new directory named "new_folder" in the current directory.

rmdir (Remove Directory):

- Explanation: Removes an empty directory.
- Example: Running rmdir empty_folder would remove the directory named "empty_folder" if it is empty.

man (Manual):

- Explanation: Displays the manual pages for a specified command.
- Example: Running man ls would show the manual pages with detailed information about the ls command.

echo:

- Explanation: Displays text or variables as output.
- Example: Running echo "Hello, world!" would output "Hello, world!" in the terminal.

> (Output Redirection):

- Explanation: Redirects the output of a command to a file and overwrites the file if it already exists.
- Example: Running echo "Hello" > greeting.txt would write the text "Hello" to a file named "greeting.txt" or overwrite the file if it exists.

>> (Append Output):

- Explanation: Redirects the output of a command and appends it to a file.
- Example: Running echo "World!" >> greeting.txt would append the text "World!" to the end of the "greeting.txt" file.

rm (Remove):

- Explanation: Deletes files or directories.
- Example: Running rm file.txt would delete the file named "file.txt" from the current directory.

mv (Move):

- Explanation: Moves or renames files and directories.
- Example: Running mv file.txt new_directory/file_renamed.txt would move the file "file.txt" to the "new_directory" and rename it as "file_renamed.txt".

cp (Copy):

- Explanation: Copies files and directories.
- Example: Running cp file.txt backup/file_copy.txt would create a copy of "file.txt" named "file_copy.txt" in the "backup" directory.

locate:

- Explanation: Searches for files and directories in a prebuilt database.
- Example: Running locate myfile.txt would search for the file named "myfile.txt" in the prebuilt database and display its path if found.

updatedb:

- Explanation: Updates the database used by the locate command to reflect recent changes in the file system.
- Example: Running updatedb would update the database, allowing the locate command to provide up-to-date search results.

passwd:

- Explanation: Allows a user to change their password.
- Example: Running passwd would prompt the user to enter their current password and then set a new password.

Remember to exercise caution when using commands like rm as they can permanently delete files. It's always a good practice to double-check before executing such commands.

## Users and Privileges

In the ls -la output, the "rwx" refers to the permissions associated with a file or directory. The permissions are displayed for three different entities: the owner, the group, and other users. Each entity has three permission categories: read (r), write (w), and execute (x). Here's a breakdown of what each permission category represents:

- Read (r): Allows the entity to read or view the contents of a file or the names of files within a directory.
- Write (w): Enables the entity to modify or write to a file or add, delete, or rename files within a directory.
- Execute (x): Grants the entity the permission to execute a file or enter a directory. For directories, execute permission is required to access its contents.

In the ls -la output, the permissions are displayed as a series of nine characters. The first character represents the file type (e.g., - for a regular file, d for a directory). The next three characters represent the owner's permissions, followed by the group's permissions, and then the permissions for other users.

For example, let's consider an ls -la output line:

- rwxr-x--- 1 user group 4096 May 10 12:34 myfile.txt

In this example, the permissions are broken down as follows:

- rwxr-x---: The first character indicates that it is a regular file. The following three characters (rwx) represent the owner's permissions (read, write, and execute). The next three characters (r-x) represent the group's permissions (read and execute). The last three characters (---) represent the permissions for other users (no permissions).
- 1: Indicates the number of hard links to the file.
- user: Refers to the owner of the file.
- group: Refers to the group assigned to the file.
- 4096: Indicates the file size in bytes.
- May 10 12:34: Specifies the date and time of the last modification.
- myfile.txt: Represents the name of the file.

It's worth noting that if a permission is not granted for a particular entity, a hyphen (-) is displayed in its place. Additionally, the output can include additional information such as special permissions, ownership, and timestamps.

Here are explanations and examples of the commands mentioned in this video. Please note, Teachable blocks the mention of some of the sensitive paths shown in the video, so we cannot display them in text format here:

chmod (Change Mode):

- Explanation: Changes the permissions of a file or directory.
- Example: Running chmod +x script.sh would add the execute permission to the file "script.sh", allowing it to be executed as a script.

![](Linux/image8.png)

adduser:

- Explanation: Creates a new user account.
- Example: Running adduser john would create a new user account with the username "john" and prompt for additional user information.

su (Switch User):

- Explanation: Allows a user to switch to another user account.
- Example: Running su jane would switch to the user account "jane" after entering the password for that account.

/etc/sudoers:

- Explanation: Displays the content of the "/etc/sudoers" file, which contains configuration information for the sudo command.
- Example: Running /etc/sudoers would display the configuration directives for sudo access and permissions.

sudo -l:

- Explanation: Lists the commands a user is allowed to run with sudo privileges.
- Example: Running sudo -l would display the commands and permissions available to the current user with sudo access.

Please note that some of these commands require administrative privileges, and caution should be exercised when modifying system files or working with user accounts.

## Common Network Commands

ip a:

- Explanation: Displays the network interfaces and their associated IP addresses.
- Example: Running ip a would show information about network interfaces, including their IP addresses, MAC addresses, and other details.

ifconfig:

- Explanation: Displays the configuration and status of network interfaces.
- Example: Running ifconfig would show the configuration details, including IP addresses, MAC addresses, and other information for active network interfaces.

iwconfig:

- Explanation: Displays the configuration and status of wireless network interfaces.
- Example: Running iwconfig would show the configuration details, such as wireless signal strength, frequency, and encryption information, for active wireless interfaces.

ip n:

- Explanation: Displays the Neighbor Table, which contains the IP-to-MAC address mappings for devices in the local network.
- Example: Running ip n would show the IP and MAC addresses of devices that have recently communicated with the current device.

arp -a:

- Explanation: Displays the ARP (Address Resolution Protocol) cache, which maps IP addresses to MAC addresses.
- Example: Running arp -a would show the IP and MAC addresses of devices that have been resolved recently by the ARP protocol.

ip r:

- Explanation: Displays the routing table, which contains information about network routes.
- Example: Running ip r would show the routing table, including destination networks, gateway IP addresses, and network interfaces.

route:

- Explanation: Displays or manipulates the IP routing table.
- Example: Running route would display the routing table, similar to the ip r command.

ping:

- Explanation: Sends ICMP echo requests to a specified IP address to check network connectivity and measure round-trip time.
- Example: Running ping 8.8.8.8 would send ICMP echo requests to the IP address "8.8.8.8" (Google's DNS server) and display the round-trip time and packet loss statistics.

These commands are commonly used for network troubleshooting, configuration, and gathering network-related information in Linux systems.

## Viewing Creating and Editing Files

echo "hello" > hey.txt:

- Explanation: Creates a new file named "hey.txt" with the content "hello" and overwrites the file if it already exists.
- Example: Running echo "hello" > hey.txt would create a file named "hey.txt" and write the word "hello" into it.

echo "hello again" >> hey.txt:

- Explanation: Appends the content "hello again" to an existing file named "hey.txt" or creates a new file if it doesn't exist.
- Example: Running echo "hello again" >> hey.txt would append the text "hello again" to the end of the "hey.txt" file.

touch newfile.txt:

- Explanation: Creates a new empty file named "newfile.txt" or updates the timestamp of an existing file to the current time.
- Example: Running touch newfile.txt would create an empty file named "newfile.txt" if it doesn't exist or update its timestamp if it already exists.

nano newfile.txt:

- Explanation: Opens the text editor Nano and allows you to create or edit the content of a file named "newfile.txt".
- Example: Running nano newfile.txt would open the Nano editor, where you can enter or modify text in the "newfile.txt" file.

mousepad newfile.txt:

- Explanation: Opens the Mousepad text editor and allows you to create or edit the content of a file named "newfile.txt".
- Example: Running mousepad newfile.txt would open the Mousepad editor, where you can enter or modify text in the "newfile.txt" file.

These commands are commonly used for file manipulation and editing in Linux systems. The echo command is used to print text or variables to the terminal or redirect them to files. The touch command is used to create or update file timestamps. The nano and mousepad commands are text editors that allow you to create and modify files directly from the terminal.

## Starting and Stopping Services

Here are explanations and examples of the commands mentioned in this video:

sudo service apache2 start:

- Explanation: Starts the Apache web server service.
- Example: Running sudo service apache2 start would initiate the Apache web server and make it available for serving web pages.

sudo service apache2 stop:

- Explanation: Stops the Apache web server service.
- Example: Running sudo service apache2 stop would halt the running Apache web server, shutting down any active web page serving.

python3 -m http.server 80:

- Explanation: Starts a simple HTTP server using Python on port 80.
- Example: Running python3 -m http.server 80 would start a basic HTTP server on port 80, allowing you to serve files from the current directory.

sudo systemctl enable ssh:

- Explanation: Enables the SSH (Secure Shell) service to start automatically on system boot.
- Example: Running sudo systemctl enable ssh would configure the system to start the SSH service during system startup.

sudo systemctl disable ssh:

- Explanation: Disables the SSH service from starting automatically on system boot.
- Example: Running sudo systemctl disable ssh would prevent the SSH service from starting automatically during system startup.

These commands are frequently used in Linux systems for managing services, starting and stopping processes, and enabling or disabling specific services at system startup. The sudo command is used to execute commands with superuser privileges. The service and systemctl commands are used to manage system services.

## Installing and Updating Tools

Here are explanations and examples of the commands mentioned in this video:

sudo apt update && sudo apt upgrade:

- Explanation: Updates the package lists and upgrades installed packages on a Debian-based Linux system using the APT package manager.
- Example: Running sudo apt update && sudo apt upgrade would update the package lists to retrieve information about available updates, and then upgrade the installed packages to their latest versions.

sudo apt install cron-daemon-common:

- Explanation: Installs the "cron-daemon-common" package using APT. Cron is a time-based job scheduler in Linux systems, and the "cron-daemon-common" package provides common files and utilities for the cron daemon.
- Example: Running sudo apt install cron-daemon-common would download and install the "cron-daemon-common" package on the system.

sudo git clone [https://github.com/Dewalt-arch/pimpmykali.git](https://github.com/Dewalt-arch/pimpmykali.git):

- Explanation: Clones a Git repository from the specified URL using the Git version control system.
- Example: Running sudo git clone [https://github.com/Dewalt-arch/pimpmykali.git](https://github.com/Dewalt-arch/pimpmykali.git) would clone the repository from the given URL and create a local copy of the repository's files and version history.

These commands are commonly used in Linux systems for updating packages, installing new software, and managing version-controlled repositories. The sudo command is used to execute commands with superuser privileges. The apt command is used for package management in Debian-based distributions. The git command is used for version control and working with Git repositories.

## Scripting with Bash

Ping Sweep:ping a device and if it is live show me the result.

Code:

#!/bin/bash

if [ "$1" == "" ]

then

echo "You forgot an IP address!"

echo "Syntax: ./ipsweep.sh 192.168.1"

else

for ip in `seq 1 254`; do

ping -c 1 $1.$ip | grep "64 bytes" | cut -d " " -f 4 | tr -d ":" &

done

fi

![](Linux/image7.png)

This Bash script is a simple tool to perform an IP sweep across a subnet. Here's an explanation of the code, broken down step by step:

### **1. Shebang Line**

#!/bin/bash

- Indicates that the script should be executed using the Bash shell.

### **2. Check for Missing Argument**

if [ "$1" == "" ]

then

echo "You forgot an IP address!"

echo "Syntax: ./ipsweep.sh 192.168.1"

- This checks if the user provided an argument (subnet) when running the script.
- $1 refers to the first command-line argument passed to the script.
- If no argument is provided ("$1" is empty), the script prints an error message and an example of the correct syntax.

### **3. Else Clause for IP Sweep**

else

for ip in `seq 1 254`; do

- If the user provides a subnet (e.g., 192.168.1), the script enters this block.
- seq 1 254 generates a sequence of numbers from 1 to 254 (representing the range of host IDs in a Class C subnet).
- The for loop iterates over each number, assigning it to the variable ip.

### **4. Ping Each Address**

ping -c 1 $1.$ip | grep "64 bytes" | cut -d " " -f 4 | tr -d ":" &

- **ping -c 1 $1.$ip**: Sends a single ping (-c 1) to the IP address $1.$ip. For example, if $1 is 192.168.1, it pings 192.168.1.1, 192.168.1.2, ..., up to 192.168.1.254.
- **| grep "64 bytes"**: Filters the output of ping to find lines containing "64 bytes", which indicate a successful response.
- **| cut -d " " -f 4**: Extracts the 4th field (IP address of the responding host) from the line.
- **| tr -d ":"**: Removes the trailing colon (:) from the IP address.
- **&**: Runs the ping command in the background to speed up the process by allowing multiple pings to execute simultaneously.

### **5. End the Conditional Block**

done

fi

- The loop continues until all IPs in the range have been processed.
- The script ends after completing the conditional block.

### **What It Does**

- The script performs a sweep of all IP addresses in a given subnet (e.g., 192.168.1.1 to 192.168.1.254) to find which ones are active and responsive to a ping.
- Active IPs are printed to the terminal in a clean format.

### **Example Usage**

./ipsweep.sh 192.168.1

### **Output Example**

If the subnet 192.168.1 has active devices at .1, .5, and .100, the output might be:

192.168.1.1

192.168.1.5

192.168.1.100

### **Potential Issues**

1. **Background Processes**: Using & in the loop starts many background processes, which might overwhelm the system if the range is large.
2. **Dependency on Output Format**: The script relies on the exact format of the ping command output, which may vary across systems.
3. **No Error Handling**: There’s no mechanism to handle errors (e.g., invalid subnet formats).

# Linux 101

## Introduction to the Command Line

Commands are case sensitive.

![](Linux/image1.png)

currentuser@hostname:currentworkingdirectory root (dollar) or user (pound)

For help and options with a command: man or info or --help

Also use explainshell.com webpage.

more and less commands to see files with multiple pages of a .txt.

## Files and the filesystem

### Hierarchy Standard

/bin: important executable programs

/boot: all files needed to boot the system like the Linux kernel

/dev: all are devices

/etc: where most configurations files are kept

/home: the personal directories of all users

/lib: libraries for programs to run

/media: mount point for removable devices

/mnt: also a mountpoint

/opt: for software installed without the distribution package system.

/proc: the dev directory

/root: home directory of the root user

/sbin: bin directory for superuser root

/tmp: contain temporary files on the system, not to be use to store important files

/usr: contains important subdirectories

/var: also contains important subdirectories like /var/log

### Devices, Partitions, and Mounting

![](Linux/image5.png)

less /etc/fstab : to view partitions of the disk

mount to view all mounted devices

df -h shows the size of each mounted file

du -sh ~ disk usage

head shows the first 10 rows

tail shows the last 10 rows, also can be used to check on log updates live.

diff can check the difference in a line

ln can be used to link to a file or link a directory; it can be hard or soft link. Hard links will remain existing even if the linked file is removed.

find can be use to search for files in a directory hierarchy

locate can also be use to find a file

which can be use to find a directory

### Absolute and Relative Paths

Absolute paths are the ones that use all the path to go to desire destination or file

While relative is the one that searches from the current path that you are to the inside of the files that it has

### Working With Files and Directories

touch can be use to update the modified time of a file

cp to copy a file

mv to move a file and also rename the file

rm to delete a file, but not move to a recycle bin.

mdir can create a directory

rmdir to delete a directory but only if the directory is empty

### Spaces in Paths and Filenames

When a file name have spaces it can be use a “\” ex: file\ name.txt or to use single or double quotes”file name.txt”

### File and Path Expansion

- wildcard matches any sequence

? wildcard matches any one character

[] wildcard to use to search between specific characters and ranges

### Compressing and Archiving Files

zip to zip one or more files

unzip to unzip

To zip the content of directories with them it should use “-r “

tar can be use to archive

## User and Groups

### Working with users and groups

who, user and w can be used to check on the user.

On the etc/passwd file there is a list with all the users. In the etc/shadow password it can be found the hashes of the passwords of each user.

![](Linux/image3.png)

user:password:userid,uniqueid,systemaccount,homedirectory,defaultshell

etc/group

![](Linux/image2.png)

## Installing Software

### Linux Package Management Debian Systems

It uses Deb packages to install programs.

apt can be used to install updates and upgrades.

apt install

which can be use to search is an app is installed

### Manually Installing Software

When there are no packages, we need to install a program source code.

wget can be use to download a tar from url of a software.

Then we can use tar to decompress the tar file.

Then we can use the ./configure so it can create a Makefile to install the files

Then we can run make to compile the files.

Now we can use sudo make install to install the software.

## Shells

### Common Command Line Shells

Bash is the default shell on most systems

KSH is another popular shell but it acts like bash.

CSH and TCSH are popular among programmers.

Zsh is the default shell in Kali

One difference between shells are the command systems.

### Environment Variables

Variables are saved in upper letters as a standard and we can create more variables defining them with the equal sign. Variables can be globally exported using export.

### Startup Files

.bashrc is hidden in linux. And they have aliases that can be created and modified. This can enable customization in linux.

### Redirecting Input and Output

All the commands use 3 different files that are standard in, our and error. These files are always open and let the shell function.

### Pipes

It can be use to send the output of a command as an input of another command with the |

### Command History

The history command lets you look at all the commands that have been used. It can be used as an exclamation sign with a number.

### Command Substitution

Replace a command with its output using backticks ` ` or also using a dollar sign and parentheses.

## More Utilities

### Searching and Processing Text

grep can be used to find lines and words that match the desired search.

Also it can be use sort to order the data

Also to take off duplicate lines that are adjacent it can be use uniq

wc can count the lines and words in a file

### Manipulating Text

sed utility is for filtering and transforming text.

ak can also be use to search and send specific results

tr can be use to replace inputs

### Networking

ping can be used to see if the host is available.

ifconfig can be used to configure the devices. Also ip can be used for the same.

ip route and route can be also use to route networks via a gateway

netstat tool that displays current connections and statistics.

### File Transfer Utilities

scp copy send and receive file across the network using SSH protocol. It needs the file and the address ip and directory to send the file.

rsync can be used to sync devices files and directories like backups.

### Converting Text Files

![](Linux/image9.png)

## Text Editors

### Nano

In nano shortcuts are at the end of the page. It is one of the most simple and common ones to use. It can search, delete, undo, copy, cut, etc.

### Vim

Full feature text editor. If vim is not installed it should use the packet installer.

## Process Management

### Process Information

ps command can be used to check all the processes in a terminal window.

top can be used to check on the load of each task.

### Foreground and Background Processes

It can have one foreground process but multiple background processes. To do this it should be added with the & at the end of the process. Also it can be stopped with the crtl + z

Also to move a process to the background it can be used in the bg.

And to move to the front ground it should be use the fg

With jobs it can check which processes are running or stopped.

### Managing Processes

![](Linux/image4.png)

Kill can be used to terminate tasks, you should know the pid.

### Scheduling Processes with Crontab and Init.d

Process can be scheduled to run at another time. It can be used to schedule at a specific time with the crontab. Processes can be run daily, weekly, monthly.

Init.d can be used to check on the startup processes from the OS.

## Regular Expressions

### Searching

Four primary components to regular expressions:

- Character classes: specify the characters we want to match and not match. Each set of brackets matches a character class.
- Quantifiers: indicate the number of characters we require minimum and maximum.
- Alternation groups: let the change between two options with a vertical bar
- Anchors: where a match starts and where it ends.

### 

## Scripting

### Basics

Bash commands can be stored in a file and can be executed by running the script. This can be run with the bash command if not they should be executable to be able to run without the bash command.

### Control Structures

Conditionals allow scripts to take different actions and are referred to as if then rules.

### Loops

When an action needs to be repeated a number of times. 2 types

Definite: are loops that we know the number of loops it will require

Indefinite: are the ones we don't know the number of times it will be executed