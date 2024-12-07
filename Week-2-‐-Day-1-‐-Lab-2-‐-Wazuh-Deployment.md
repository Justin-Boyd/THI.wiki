# Task 1

Access the Server instance provided and download the Wazuh installation assistant along with its configuration file using the following commands:
* curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh
* curl -sO https://packages.wazuh.com/4.7/config.yml

![Task 1](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Wazuh%20Deployment/Task%201.png)

# Task 2

Edit the config.yml file to update the IP addresses with the specific values for your Linux machine.

![Task 2](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Wazuh%20Deployment/Task%202.png)

# Task 3

Execute the Wazuh installation assistant with --generate-config-files to create the essential Wazuh cluster key, certificates, and passwords.

![Task 3](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Wazuh%20Deployment/Task%203.png)

# Task 4

Use the Wazuh installation assistant to install and configure the Wazuh indexer, specifying the --wazuh-indexer option and the node as defined in config.yml.

![Task 4](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Wazuh%20Deployment/Task%204.png)

# Task 5

Test the cluster installation by retrieving the admin password from wazuh-passwords.txt inside wazuh-install-files.tar. Then confirm the installation's success by testing the Wazuh API using: curl -k -u admin:<ADMIN_PASSWORD> https://<INDEXER_IP>:9200.

![Task 5](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Wazuh%20Deployment/Task%205.png)

# Task 6

Execute the Wazuh installation assistant to install the Wazuh server, employing the --wazuh-server option along with the server name as specified in your config.yml.

![Task 6](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Wazuh%20Deployment/Task%206.png)

# Task 7

Utilize the Wazuh installation assistant to deploy and set up the Wazuh dashboard, incorporating the --wazuh-dashboard option and the designated node name from your config.yml.

![Task 7](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Wazuh%20Deployment/Task%207.png)

# Task 8

Access the Wazuh web interface by clicking on the web browser icon and logging in with the provided credentials to engage with the Wazuh deployment.

![Task 8](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Wazuh%20Deployment/Task%208.png)

# Task 9

Add a new Linux agent to your Wazuh deployment by using the agent deployment wizard in the Wazuh dashboard interface.

![Task 9](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Wazuh%20Deployment/Task%209.png)

# Task 10

Copy the command provided by the agent deployment wizard and execute it on the Client instance. Upon successful installation, you will observe the agent appearing in the Wazuh dashboard.

![Task 10](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Wazuh%20Deployment/Task%2010.png)