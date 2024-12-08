# Task 1

On the pt-station-01, use nmap to enumerate all the ports on the Honeypot machine.

![Task 1](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Setting%20Up%20a%20Honeypot/Task%201.png)

# Task 2

On the Honeypot machine, create a new user named cowrie without a password.

![Task 2](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Setting%20Up%20a%20Honeypot/Task%202.png)

# Task 3

Switch to the cowrie user and navigate to its home directory. The, use git to clone Cowrie Honeypot repository to the cowrie's directory via the following link: [https://github.com/cowrie/cowrie.git](https://github.com/cowrie/cowrie.git).

![Task 3](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Setting%20Up%20a%20Honeypot/Task%203.png)

# Task 4

Navigate to cowrie's folder and execute the following commands:
1. virtualenv --python=python3 cowrie-env
2. source /home/cowrie/cowrie/cowrie-env/bin/activate
3. pip install --upgrade -r requirements.txt

![Task 4](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Setting%20Up%20a%20Honeypot/Task%204.png)

# Task 5

Use nano to edit the /home/cowrie/cowrie/etc/cowrie.cfg.dist configuration file, and change [telnet] from enabled - false to true.

![Task 5](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Setting%20Up%20a%20Honeypot/Task%205.png)

# Task 6

Start the honeypot using the following command: /home/cowrie/cowrie/bin/cowrie start.

![Task 6](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Setting%20Up%20a%20Honeypot/Task%206.png)

# Task 7

Switch to pt-station-01, validate the presence of the honeypot by scanning the Honeypot machine using nmap. Perform an "all ports" scan.



# Task 8

Determine the services and versions of the open ports discovered in the previous task on the Honeypot machine using nmap.



# Task 9

Use Hydra to perform a brute-force attack on the Honeypot machine using the wordlist located in /home/student/Documents/15-common-usernames.txt for usernames, and /home/student/Documents/100-common-password.txt for the passwords.



# Task 10

Attempt to connect to the Honeypot machine's SSH service. After the connection is established, use the ps utility to display running processes.



# Task 11

Return to the Honeypot machine and investigate Cowrie's log for the brute-force attacks and shell activities performed in the previous task.

