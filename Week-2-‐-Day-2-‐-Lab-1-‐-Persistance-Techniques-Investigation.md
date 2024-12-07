# Task 1

Open Powershell and use it to enumerate all user accounts on the system, including those that are hidden.

![Task 1](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Persistance%20Techniques%20Investigation/Task%201.png)

# Task 2

Use Services Manager to inspect the system's services and identify any active processes associated with a local standard user account. Ensure that only running processes are displayed and exclude services linked to empty user accounts, as well as system or NT AUTHORITY\LocalSystem users.

![Task 2](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Persistance%20Techniques%20Investigation/Task%202.png)

# Task 3

Use Powershell to identify the executable associated with a known malicious service by inspecting its configuration details.

![Task 3](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Persistance%20Techniques%20Investigation/Task%203.png)

# Task 4

Use Powershell to scan for and list any services on the system that are used for remote access, indicating a potential backdoor to the endpoint.

![Task 4](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Persistance%20Techniques%20Investigation/Task%204.png)

# Task 5

Employ Powershell to inspect the current configuration of Windows Defender and list any defined exclusions for file paths, processes, or file types.

![Task 5](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Persistance%20Techniques%20Investigation/Task%205.png)

# Task 6

Utilize Powershell to change the current directory to a specified path and then list all files within that directory, including hidden ones.

![Task 6](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Persistance%20Techniques%20Investigation/Task%206.png)

# Task 7

Leverage Sysinternals Autoruns to investigate if a particular script is configured to execute automatically at system boot via Windows Registry settings, identify the property in the Name field of the Registry key that is associated with the backdoor.

![Task 7](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Persistance%20Techniques%20Investigation/Task%207.png)