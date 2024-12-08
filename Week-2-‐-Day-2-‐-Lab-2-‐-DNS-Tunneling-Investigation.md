# Task 1

On the Server machine, clone the Iodine DNS tunneling project from [Github](https://github.com/yarrick/iodine.git) and compile it by running 'make' and 'make install' commands.

![Task 1](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/DNS%20Tunneling%20Investigation/Task%201.png)

# Task 2

Execute the Iodine daemon using the password "Iodine", and specify a different first two octets of the server IP address (x.x.0.1), along with the subdomain "dns.server-01.lan".

![Task 2](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/DNS%20Tunneling%20Investigation/Task%202.png)

# Task 3

Switch to the Client machine and clone and install Iodine from Github, replicating the steps from the first task.

![Task 3](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/DNS%20Tunneling%20Investigation/Task%203.png)

# Task 4

Launch Wireshark and initiate network traffic monitoring on the "any" interface.

![Task 4](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/DNS%20Tunneling%20Investigation/Task%204.png)

# Task 5

Without closing Wireshark, connect to the server via SSH using the username "student" and the password "Aa123456".

![Task 5](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/DNS%20Tunneling%20Investigation/Task%205.png)

# Task 6

Switch back to Wireshark and use it to filter for DNS traffic and identify the DNS packets.

![Task 6](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/DNS%20Tunneling%20Investigation/Task%206.png)

# Task 7

Disconnect the SSH session and start the Iodine client using the previously specified password "Iodine" and the subdomain dns.server-01.lan.

![Task 7](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/DNS%20Tunneling%20Investigation/Task%207.png)

# Task 8

Restart the packet capture in Wireshark, then open a new terminal and establish a new SSH connection to the Iodine IP server determined in Task 2.

![Task 8](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/DNS%20Tunneling%20Investigation/Task%208.png)

# Task 9

On Wireshark, confirm that the filter is set to DNS; if not, adjust it accordingly.

![Task 9](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/DNS%20Tunneling%20Investigation/Task%209.png)

# Task 10

Analyze the DNS traffic in Wireshark, focusing on the domain names and the contents of each DNS request.

![Task 10](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/DNS%20Tunneling%20Investigation/Task%2010.png)