# Task 1

Analyze the provided memory dump file named stuxnet.vmem using Volatility and identify the operating system profile.

![Task 1](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Process%20Investigation/Task%201.png)

# Task 2

Using Volatility with the identified profile from the previous task, investigate the active processes in the stuxnet.vmem memory dump. Employ either pslist or pstree to review the processes, focusing on PID/PIDD values and the process names.

![Task 2](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Process%20Investigation/Task%202.png)

# Task 3

Examine the network activity within the stuxnet.vmem memory dump by utilizing the connscan and socekts plugins in Volatility, focusing on identifying any connections or sockets associated with the PIDs of the suspicious processes identified earlier.

![Task 3](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Process%20Investigation/Task%203.png)

# Task 4

Examine DLLs loaded by suspicious processes in stuxnet.vmem memory dump using the dlllist command in Volatility with the wc -l flag to count the amount of DLLs loaded.

![Task 4](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Process%20Investigation/Task%204.png)

# Task 5

Search for specific DLLs within each process that appears suspicious in the stuxnet.vmem file. Use dlllist command along with grep to filter the results and focus on the "kerberos.dll" and "netlogon.dll" DLLs.

![Task 5](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Process%20Investigation/Task%205.png)

# Task 6

Utilize the malfind command in Volatility to detect potential code injection within processes lacking the "kerberos.dll" and "netlogon.dll".

![Task 6](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Process%20Investigation/Task%206.png)

# Task 7

Create a directory named "proc-dump" and extract copies of the memory segments identified by malfind.

![Task 7](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Process%20Investigation/Task%207.png)

# Task 8

Generate MD5 hashes for the process dump files located in the proc-dump directory. Use the md5sum command to create hashes for all ".dmp" files, then utilize VirusTotal to look up these hashes to identify any known malicious signatures.

![Task 8](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Process%20Investigation/Task%208.png)