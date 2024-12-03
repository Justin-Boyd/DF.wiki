# Task 1

Create a directory named Evidence on your desktop. Then, open Notepad and type the sentence: The quick brown fox jumps over the lazy dog.

![Task 1](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Memory%20Aquisition/Task%201.png)

# Task 2

Open the Task Manager to locate the Notepad process, then create a dump file by right-clicking on it and selecting the Create dump file option.

![Task 2](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Memory%20Aquisition/Task%202.png)

# Task 3

Use the Command Prompt to execute the Strings tool from the Sysinternals Suite on your Desktop on the previously created dump file. Save the output to the Evidence directory in a file named notepad-mem.txt. Then, open this file to search for the unique sentence.

![Task 3](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Memory%20Aquisition/Task%203.png)

# Task 4

Open "AccessData FTK Imager" from the Tools directory on your desktop and select the Memory Capture option to begin capturing system memory.

![Task 4](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Memory%20Aquisition/Task%204.png)

# Task 5

In FTK Imager, create a memory dump file by setting the "Evidence" directory as the Destination Path and naming the file "Memory001.mem", then initiate the memory capture process.

![Task 5](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Memory%20Aquisition/Task%205.png)

# Task 6

Open the Memory001.mem dump file in HxD from the Tools directory on your desktop and search for the phrase: The quick brown fox jumps over the lazy dog.

![Task 6](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Memory%20Aquisition/Task%206.png)

# Task 7

Close HxD, then use FTK Imager to create a new memory dumped named "Memory002.mem", following the steps explained in the previous tasks.

![Task 7](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Memory%20Aquisition/Task%207.png)

# Task 8

Load both "Memory001.mem" and "Memory002.mem" into HashMyFiles from the Tools directory on your desktop to verify if the memory has been changed between captures by comparing hashes.

![Task 8](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Memory%20Aquisition/Task%208.png)