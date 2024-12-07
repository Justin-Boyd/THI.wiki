# Task 1

On the Linux machine, enter the directory named shells in the user's home directory and generate a Windows reverse shell using msfvenom as an executable file shell.exe with the following parameters:
Architecture (-a): x86
Platform: Windows
Payload (-p): shell_reverse_tcp
Port: 1337
Host: The machine's IP
Encoding (-e): x86/shikata_ga_nal
Bad Characters (-b): "\x00"
Iterations (-i): 3
Format (-f): exe

![Task 1](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Obfuscating%20Code%20and%20Executables/Task%201.png)

# Task 2

Scan the previously created Windows reverse shell file using ClamAV to check for malicious signatures.

![Task 2](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Obfuscating%20Code%20and%20Executables/Task%202.png)

# Task 3

Use UPX to pack the previously created shell.exe with the highest compression level and apply the --brute option for aggressive compression. Save the new files as ushell.exe.

![Task 3](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Obfuscating%20Code%20and%20Executables/Task%203.png)

# Task 4

Rescan the UPX-packed ushell.exe with clamAV to evaluate how the packing process affects its detectability by antivirus software.

![Task 4](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Obfuscating%20Code%20and%20Executables/Task%204.png)

# Task 5

Open another terminal window and launch sudo msfconsole; set up a listener with the same LHOST , LPORT, and payload parameters as those used for the reverse shell executable.

![Task 5](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Obfuscating%20Code%20and%20Executables/Task%205.png)

# Task 6

Switch to the provided Windows machine and transfer the packed reverse shell executable ushell.exe from the Linux machine to the user's desktop on the target Windows machine using the Secure Copy Protocol (SCP).

![Task 6](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Obfuscating%20Code%20and%20Executables/Task%206.png)

# Task 7

Execute the reverse shell ushell.exe on the Windows machine and verify the connection in the msfconsole listener on the Linux machine.

![Task 7](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Obfuscating%20Code%20and%20Executables/Task%207.png)

# Task 8

On the Linux machine open a new terminal window, and enter the shells directory again, once inside, launch Shellter to create a new reverse shell.

![Task 8](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Obfuscating%20Code%20and%20Executables/Task%208.png)

# Task 9

Use Shellter in Auto mode to inject a payload into cpu-z_2.09-en.exe already located in the shells directory with the following options:
* Enable stealth mode
* Use a listed payload (win_exec)
* Use net user backdoor /add as the command

![Task 9](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Obfuscating%20Code%20and%20Executables/Task%209.png)

# Task 10

Scan the executable with the injected shellcode using ClamAV to determine its detectability after the Shellter injection process.

![Task 10](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Obfuscating%20Code%20and%20Executables/Task%2010.png)

# Task 11

Transfer the modified executable to the user's desktop on the Windows machine using SCP and execute it to run the installation process.

![Task 11](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Obfuscating%20Code%20and%20Executables/Task%2011.png)

# Task 12

Verify the creation of a backdoor user by executing the "net user" command on the Windows machine.

![Task 12](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Obfuscating%20Code%20and%20Executables/Task%2012.png)