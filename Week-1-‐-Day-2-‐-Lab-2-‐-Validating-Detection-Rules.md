# Task 1

Inspect all incoming and outgoing network traffic associated with the eth0 interface using tcpdump Sudo privileges are required. The process should be terminated using the Ctrl + C key combination.

![Task 1](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Validating%20Detection%20Rules/Task%201.png)

# Task 2

Inspect network traffic that involves only the ICMP protocol using the tcpdump.

![Task 2](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Validating%20Detection%20Rules/Task%202.png)

# Task 3

Add an alert in Snort's local rule file located in /etc/snort/rules/local.rules based on the following specifications:
* The rule alerts network traffic that is communicated via the ICMP protocol for any source and destination.
* When ICMP network traffic is detected, the "ICMP Traffic  Detected" message should appear.
* The sid of the rule should be set to 1000001.
* The rev of the rule should be set to 1.

![Task 3](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Validating%20Detection%20Rules/Task%203.png)

# Task 4

Test the previously created rule using snort. Instruct snort to print the output to the console, run in quiet mode, and use the following configuration file: /etc/snort/snort.conf.

![Task 4](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Validating%20Detection%20Rules/Task%204.png)

# Task 5

Inspect outgoing network traffic communicated only via FTP protocol using tcpdump.

![Task 5](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Validating%20Detection%20Rules/Task%205.png)

# Task 6

Add an alert in Snort's local rule file located in /etc/snort/rules/local.rules based on the following specifications:
* The rule alerts network traffic that is destined for port 21 and uses the TCP protocol.
* When TCP network traffic destined for port 21 is detected, the "TCP Traffic  Detected" message should appear.
* The sid of the rule should be set to 1000002.
* The rev of the rule should be set to 1.

![Task 6](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Validating%20Detection%20Rules/Task%206.png)

# Task 7

Test the previously created rule using snort. Instruct snort to print the output to the console, run in quiet mode, and use the following configuration file: /etc/snort/snort.conf.

![Task 7](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Validating%20Detection%20Rules/Task%207.png)