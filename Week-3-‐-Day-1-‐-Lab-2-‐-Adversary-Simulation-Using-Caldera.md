# Task 1

On the Server instance, open the web browser and navigate to the CALDERA login page using the provided shortcut. Log into the CALDERA interface using the provided credentials:
* Username: admin
* Password: admin

![Task 1](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Adversary%20Simulation%20Using%20Caldera/Task%201.png)

# Task 2

Initiate a new agent in the CALDERA system by navigating to the "agents" tab and using the "Deploy an agent" button.

![Task 2](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Adversary%20Simulation%20Using%20Caldera/Task%202.png)

# Task 3

Select the "Sandcat" agent and "linux" as the platform, update the server IP address for app.contact.http, and copy the first suggested command.

![Task 3](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Adversary%20Simulation%20Using%20Caldera/Task%203.png)

# Task 4

Switch to the Client instance and execute the previously copied command and verify the agent's appearance in the CALDERA interface.

![Task 4](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Adversary%20Simulation%20Using%20Caldera/Task%204.png)

# Task 5

Switch to the Server interface, navigate to the "adversaries" tab and choose the "Ransack" adversary profile to view its attack patterns.

![Task 5](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Adversary%20Simulation%20Using%20Caldera/Task%205.png)

# Task 6

In the Ransack profile, utilize the "Add Ability" button and configure the "Find OS Version" ability. Configure it for a Linux environment and specify the following execution parameters:
* Platform: Linux
* Executor: sh
* Payload: sandcat-inmesh.sh
* Command: uname -a

Lastly, prioritize the ability in the execution list by moving it to the first place.

![Task 6](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Adversary%20Simulation%20Using%20Caldera/Task%206.png)

# Task 7

Go to the "operations" tab in the left menu of the CALDERA interface. Start a new operation named "Attack Simulation" using the "Ransack" adversary profile, and click the "Start" button to begin the operation.

![Task 7](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Adversary%20Simulation%20Using%20Caldera/Task%207.png)

# Task 8

Monitor the execution of commands in the operation and review their output by selecting "View Output".

![Task 8](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Adversary%20Simulation%20Using%20Caldera/Task%208.png)