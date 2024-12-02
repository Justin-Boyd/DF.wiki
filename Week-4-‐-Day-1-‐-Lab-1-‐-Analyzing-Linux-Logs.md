# Task 1

Navigate to /var/log/apache2 and look for suspicious IP activity within the contents of access.log using the cat utility.

![Task 1](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Analyzing%20Linux%20Logs/Task%201.png)

# Task 2

Use a combination of cat, awk, sort, and uniq to extract unique IP addresses from the access logs and determine the total number of lines in the log file for each IP in order to increase the suspicion regarding that IP address.

![Task 2](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Analyzing%20Linux%20Logs/Task%202.png)

# Task 3

Filter all POST requests involving the IP address using the cat and grep utilities.

![Task 3](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Analyzing%20Linux%20Logs/Task%203.png)

# Task 4

Use both the cat and grep utilities to investigate all 200 status code responses from the IP address. Find a potential target that was used by the attacker.

![Task 4](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Analyzing%20Linux%20Logs/Task%204.png)

# Task 5

Filter all requests involving old_login.php, using both the cat and grep utilities.

![Task 5](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Analyzing%20Linux%20Logs/Task%205.png)

# Task 6

Based on filtered results from the previous task, locate the user name the attacker extracted from the database using the last related request.

![Task 6](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Analyzing%20Linux%20Logs/Task%206.png)

# Task 7

The next step in the Cyber Attack Kill Chain following the exploitation phase is the installation, in which an attacker leaves a backdoor providing future access to the system. Following the attack's timeline, locate the backdoor.

![Task 7](https://github.com/Justin-Boyd/DF/blob/main/Images/Labs/Analyzing%20Linux%20Logs/Task%207.png)