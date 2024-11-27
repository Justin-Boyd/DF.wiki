# Network Forensics



## Network Forensics vs Network Monitoring



## Network Traffic Capture



## Benefits and Challenges of Network Investigations



## Log Data Sources



## Additional Data Sources



## Proxy Servers



## Investigation Focus



## Network Forensic Tools



## Wireshark Statistics



## Finding Files Transferred (Malware or Unauthorized Data Transfer)



![Finding Files Transferred (Malware or Unauthorized Data Transfer)](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Finding%20Files%20Transferred%20(Malware%20or%20Unauthorized%20Data%20Transfer).png)



## Inspecting SSL/TLS Traffic (Encrypted C&C or Exfiltration Attempts)



![Inspecting SSL/TLS Traffic (Encrypted C&C or Exfiltration Attempts)](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Inspecting%20SSL%20TLS%20Traffic%20(Encrypted%20C%26C%20or%20Exfiltration%20Attempts).png)



## Analyzing Connection Logs for Suspicious Activity



![Analyzing Connection Logs for Suspicious Activity](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Analyzing%20Connection%20Logs%20for%20Suspicious%20Activity.png)



## Traffic Alerts That Could Be Missed



## TCPReplay



## Replaying Traffic



![Replaying Traffic](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Replaying%20Traffic.png)



## Consider the Real World Scenario

* 

## Knowledge Check

a

A. 

B. 

C. 

D. 

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

a

A. Protects networks from malware.

B. Parses email records.

C. Replays captured network traffic.

D. Creates virtual network environments.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

a

<details><summary>Answer</summary>
  <pre>
  False
  </pre>
</details>

## Summary



# Log Analysis



## Importance of Logs



## Log Classification



## Logging Level



![Logging Level](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Logging%20Level.png)

## Log Structure



## Windows Event Viewer

![Windows Event Viewer](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Windows%20Event%20Viewer.png)

## Log Collectors



## Correlating Logs



## Time Synchronization



## Logs on Linux



![Logs on Linux](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Logs%20in%20Linux.png)

## Log Examples



## Application Logs



## Searching through Logs



## Relevant Commands



## Using Grep to Detect Failed SSH Logins



![Using Grep to Detect Failed SSH Logins](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Using%20Grep%20to%20Detect%20Failed%20SSH%20Logins.png)



![Using Grep to Detect Failed SSH Logins](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Using%20Grep%20to%20Detect%20Failed%20SSH%20Logins%202.png)

## Expanding the Search: List All Attempted Usernames



![Expanding the Search: List All Attempted Usernames](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Expanding%20the%20Search%20List%20All%20Attempted%20Usernames.png)



## Extract Attacker's IP Addresses

![Extract Attacker's IP Addresses](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Extract%20Attackers'%20IP%20Addresses.png)



## Count Attempts per IP Address

![Count Attempts per IP Address](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Count%20Attempts%20per%20IP%20Address.png)



## List Dates of Brute-Force Attempts

![List Dates of Brute-Force Attempts](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/List%20Dates%20of%20Brute-Force%20Attempts.png)



## Consider the Real World Scenario

* 

## Knowledge Check

a

A. System logs

B. Application logs

C. Surveillance logs

D. Security logs

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

a

A. /var/log

B. /usr/bin

C. /var/www

D. /home/logs

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

a

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary



# Windows Logs

## Logging On Windows



## Windows Event Viewer



## What to Look for in the Event Viewer



![What to Look for in the Event Viewer](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/What%20to%20Look%20for%20in%20the%20Event%20Viewer.png)

## Event Viewer Log Filtering



![Event Viewer Log Filtering](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Event%20Viewer%20Log%20Filtering.png)

## Useful Event IDs

| Event ID | Description |
| :--- | :--- |
| 4624 |  |
| 4625 |  |
| 4648 |  |
| 1102 |  |
| 4720 |  |
| 4732 |  |
| 4663 |  |
| 4672 |  |

## Process-Related IDs

| Event ID | Description |
| :--- | :--- |
| 4688 |  |
| 4946 |  |
| 7001 |  |
| 7022 |  |
| 7045 |  |

## Alternative Utilities



![Alternative Utilities](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Alternative%20Utilities.png)

## Consider the Real World Scenario

* 

## Knowledge Check

a

A. 4624

B. 4720

C. 4688

D. 4672

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

a

A. A user account was created.

B. A service was installed on the system.

C. A new process was created.

D. An account failed to log on.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

a

<details><summary>Answer</summary>
  <pre>
  False - 
  </pre>
</details>

## Summary



# Timeline Analysis and Reporting

## The Objective of Every Investigation



## Event Correlation



## Timeline Creation



## Filesystem Timeline vs Super Timeline

| Aspect | Filesystem Timeline | Super Timeline |
| :--- | :--- | :--- |
| Definition |  |  |
| Mechanism |  |  |
| Difficulty |  |  |
| Use |  |  |

## Super Timeline Creation Tools



## Creating a Timeline Using Autopsy



![Creating a Timeline Using Autopsy](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Creating%20a%20Timeline%20Using%20Autopsy.png)

## Overcoming Tampering



## Consider the Real World Scenario

* 

## Knowledge Check

a

A. It increases the complexity of the investigation.

B. It can allow the linking of previously undetected events.

C. It is only useful for technical personnel.

D. It simplifies legal proceedings.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

a

A. Editing files to make changes less noticeable.

B. Installing malware.

C. Creating new user accounts.

D. Deleting logs from the Event Viewer or events directory.

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

a

<details><summary>Answer</summary>
  <pre>
  False - 
  </pre>
</details>

## Summary

