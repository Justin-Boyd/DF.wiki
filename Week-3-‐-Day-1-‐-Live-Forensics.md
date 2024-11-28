# On-Site Forensics

## Live Forensics

Live forensics is a subfield of digital forensics that focuses on conducting forensic investigations on systems while they are still running. It is meant to be applied when the conventional digital forensics practice of powering off a device and making device images over write-blockers is not feasible.

## Live Forensics Today

Considering the growing use of virtualization and cloud technologies, taking a snapshot of a machine or remotely collecting data can be done in moments without requiring the machine to be shut down. As technology advances, more of what was previously considered live forensics is now considered part of the IR process. However, as long as people are in need of quick responses, live forensics can be applied.

## Benefits of Live Forensics

Live forensics should be considered for most investigations due to its benefits, including:
* It leads to a potentially shorter and more cost-efficient investigation process.
* Can produce reliable and court-admissible evidence on-site.
* Provides a workaround for the encryption of locked or logged-off systems.

## Drawbacks of Live Forensics

Alongside its benefits, there are also some drawbacks to live forensics, including:
* It is impossible to verify the integrity of volatile data because of its dynamic nature.
* It poses challenges with data consistency and reproduction of evidence.
* The investigator is more prone to overlook important details if anti-forensic tools were used.

## Decision-Making Diagram

![Decision-Making Diagram](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/Decision-Making%20Diagram.png)

## Decision-Making Breakdown

* If the system is a virtual machine: The decision tree will focus on acquiring volatile data (if the VM is running), capturing snapshots, and extracting
* VM-specific files like VMDK (Virtual Machine Disk) files for offline analysis.
* If the system is powered on: The priority will be to capture volatile data, such as RAM contents and live system information, before creating a forensic image of the storage media.
* If the system is powered off: The decision will primarily focus on safely acquiring a forensic image of the storage media, ensuring the integrity and chain of custody of the physical hardware.

## Live System Artifacts

* Running Processes: Details about processes currently active on the system, their memory usage, and their network activity.
* Network Connections: Information about active network connections, including open ports, network sessions, and possibly transferred data.
* Login Sessions: Active user sessions, including who is logged on and what actions they are performing.
* Temporary Files: Many applications create temporary files that may not be saved after the application is closed or the system is shut down.
* Clipboard Data: The clipboard's content can sometimes include sensitive information if a user recently copied passwords or other confidential information.
* Unsaved Documents: Documents that are open and not saved to disk may be recoverable from memory.

## Live Forensics vs Memory Forensics

The objectives of live forensics and memory forensics are similar; however, the two types have significant differences:
* Live forensics entails real-time analysis of a computer system, capturing data from the active operating system and applications without shutting them down. This approach preserves volatile data such as active network connections and running processes.
* Memory forensics is a subset of live forensics that specifically targets the contents of the system's RAM to extract information, such as program states, malware footprints, and user actions, at the time of acquisition.

## Live Analysis Toolkit

* Memory Imaging Tool: Essential for capturing volatile memory, e.g., Magnet RAM Capture.
* Network Traffic Analyzer: To monitor live network data, such as Wireshark.
* Process Viewer: To inspect active processes, such as Process Explorer, from the Sysinternals Suite.
* Registry Analyzer: For examining the Windows Registry in real time, e.g., RegRipper.
* File and Disk Inspection Tool: For non-intrusive file system analysis like The Sleuth Kit.
* Portable Scripting Environment: Such as a Python interpreter with preloaded forensic scripts.

## Additional Versatile Bundles

It's not always possible to predict what information will be important during a live investigation. Therefore, it's good to have a versatile suite of tools with purpose-specific utilities:

Sysinternals Suite
* A suite of utilities from Microsoft that provide capabilities to view detailed system information, including active processes, network traffic, and memory dumps.

NirSoft
* A collection of more than 200 utilities for Windows offering a variety of tools to retrieve information about every aspect of a PC's hardware, software, network, and security details.

## Live Forensics Documentation

Live forensics requires the investigator to interact with the target system to collect volatile data, inevitably causing some alterations to the system state. While there are specific tools that minimize the impact, it is recommended to meticulously document each action taken and its potential impact on the system to ensure the integrity of the investigation.

## Reducing the Impact

To reduce system interactions during an investigation, investigators can use "portable executables." These programs can run on the operating system without requiring an installation process or additional code libraries. These tools are especially valuable in live forensics analysis because they can be executed directly from external media such as a USB drive. Portable executables must be carefully chosen to ensure they do not significantly alter the system state or the data being analyzed.

## Consider the Real World Scenario

* In what ways can the forensic team ensure the consistency and reproducibility of evidence collected through live forensics?
* How can the forensic team effectively train and prepare themselves to handle the fast-paced and often unpredictable nature of live forensics investigations?

## Knowledge Check

What is the primary focus of live forensics?

A. Analyzing shut down systems.

B. Retrieving non-volatile data.

C. Investigating systems while they are still running.

D. Creating backup copies of data.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Which of the following is NOT an artifact of interest during live forensics?

A. Encrypted storage drives.

B. Active network connections.

C. Running processes.

D. Clipboard data.

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

The Sysinternals Suite is a collection of utilities that provides detailed system information for Windows environments.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Live forensics involves investigating systems while they are operational, focusing on volatile data.
* The rise of virtualization and cloud technologies makes live forensics increasingly relevant.
* Benefits of live forensics include quicker investigations, on-site evidence collection, and circumventing encrypted or locked systems.
* Challenges in live forensics include verifying volatile data integrity, data consistency issues, and the risk of overlooking important details.
* Decision-making differs for virtual machines, powered-on systems, and powered-off systems.
* Key artifacts include running processes, active network connections, login sessions, temporary files, clipboard data, and unsaved documents.
* Live forensics and memory forensics are related but distinct; memory forensics focuses specifically on RAM content.
* Essential live forensics tools include memory imaging tools, network analyzers, process viewers, registry analyzers, file inspection tools, and portable scripting environments.
* Sysinternals Suite and NirSoft offer versatile toolsets for Windows system analysis.
* Documentation is crucial in live forensics to record actions taken and their impact on the system.
* Portable executables are preferred to minimize system alteration during the investigation.

# Windows Live Forensics

Windows live forensics is unique due to the complexity of the Windows operating system and the wide range of data artifacts to analyze. Additionally, Windows has its own set of proprietary file formats and system structures, such as the Windows Registry, which require specialized knowledge and tools for effective forensic examination.

## Obtaining System Information

At the beginning of every live investigation, the forensic examiner should take a record of the system's information, including details about the hardware, the operating system, and the software installed on the device. This provides context about the device's capabilities and any potential security vulnerabilities that could be exploited. It also helps keep track of what system is being investigated.

## Information Gathering Commands

A few useful commands to remember are:
* systeminfo: Provides a comprehensive summary of the system, including OS configuration, hardware details, and system uptime.
* ipconfig /all: Offers detailed information about the network configuration, including IP addresses, subnet masks, and DNS servers for all network adapters.
* wmic: The Windows Management Instrumentation command-line (WMIC) utility can extract a wealth of information, such as product name, serial number, and BIOS version.

## Live Acquisition

Once the system's information is recorded, the next step is to collect relevant artifacts, such as the memory image or a copy of registry keys, if this has not been collected at this point.

Remember: Always make sure that you save the collected artifacts to a removable drive or remote storage to prevent modification of the live system.

## Logged-In Users

An interesting piece of information for most investigations is the listing of the accounts that are currently logged in or have been remotely accessed on a device.

![Logged-In Users](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/Logged-In%20Users.png)

This can help determine who was using the device at the time of an incident and trace their activities.

## Running Processes

Another important piece of information to collect is a list of programs and services actively running on a computer system at the time of acquisition.

![Running Processes](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/Running%20Processes.png)

This information is crucial for identifying malicious activities or unauthorized software that may be running on the device.

## Recently Accessed Files

If you suspect the adversary recently accessed the system and have some indication of which files they accessed, this can be confirmed using PowerShell.

![Recently Accessed Files](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/Recently%20Accessed%20Files.png)

This command will list all files in the specified directory and its subdirectories, sorted by the date and time they were last accessed.

## Saving Registry Hives

To acquire a copy of the registry, open a command prompt with administrative privileges. Use the reg command to export the specific hive you're interested in. For example, to export the SYSTEM hive, you would use:

![Saving Registry Hives](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/Saving%20Registry%20Hives.png)

You will need to repeat the process for other hives you're interested in, such as SOFTWARE, SECURITY, SAM, and DEFAULT.

## Network Connections

Network connections refer to all active or recently active connections between the device and other systems or devices over a network.

![Network Connections](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/Network%20Connections.png)

Digital forensics uses this data to map out a device's network activity, which can be crucial for investigating cybercrimes or unauthorized access.

## DNS Cache

If the connections were terminated, there could still be DNS cache records of all the domain names and their corresponding IP addresses that a system recently resolved.

![DNS Cache](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/DNS%20Cache.png)

This can be relevant in digital forensics to trace a user's internet activity and determine communication with potentially malicious servers.

## USB Devices

In some cases, you might want to retrieve a list of any external devices that have been connected to the system, such as USB drives, external hard drives, or smartphones. While this can be done using the command prompt or PowerShell, using a dedicated tool such as USBDeview is much simpler.

## USB Device Classes

| Class Identifier | Device |
| :--- | :--- |
| 01h | Audio devices: Speakers, sound cards |
| 02h/0Ah | Communication devices: Network card, modem |
| 03h | HID: Keyboard, mouse |
| 06h | Image transfer device: PTP, MTP |
| 08h | Mass storage: USB flash drive, memory card |
| 09h | USB hub |

## Consider the Real World Scenario

* Considering the rapid evolution of cyberthreats, how can forensic teams stay updated with the latest commands and tools for effectively gathering information during live investigations?
* In what ways can the data gathered from commands like Get-Childltem for recently accessed files and ipconfig /displaydns for DNS cache be cross-referenced to build a more comprehensive profile of suspect activities?

## Knowledge Check

Which command is used to export the SYSTEM hive in Windows?

A. reg query HKLM\SYSTEM

B. reg save HKLM\SYSTEM E:\SYSTEM_hive_backup.hiv

C. wmic SYSTEM

D. systeminfo SYSTEM

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

What does the netstat -ano command help determine in a live forensic investigation?

A. Registry modifications

B. Installed software

C. Active network connections

D. Running services

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

The DNS cache can be displayed using the command ipconfig /displaydns.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Initial system information gathering is crucial for understanding a device's capabilities and potential vulnerabilities.
* Key commands for information gathering include systeminfo, ipconfig /all, wmic, query user, and Get-WmiObject -Class Win32 _ Logged0n User.
* Live acquisition involves collecting artifacts like memory images and registry keys, preferably saved to external storage.
* The reg command is used to save registry hives and various other hives like SYSTEM, SOFTWARE, SECURITY, etc., each requiring individual handling.
* Identifying logged-in users and running processes is important for understanding user activities and detecting unauthorized software.
* Network connections and activities are revealed using netstat -ano and net session.
* DNS cache records, accessed through ipconfig /displaydns, provide insights into internet activity and interactions with external servers.
* Retrieving a list of connected USB devices can be simplified with specialized tools like USBDeview.

# Linux Live Forensics

## Windows vs Linux

When interrogating a Windows system, the process depends on various specialized APls and handles the communication with different system components. While this offers control over its unique features, it lacks uniformity and requires the investigator to be familiar with numerous commands. In contrast, Linux treats almost everything as a file; hardware, processes, and communications are all accessed and managed as files. This provides a consistent way to integrate the system and interact with resources using file operations.

## Linux Artifacts Locations

In a Linux system, artifacts relevant to digital forensics can be found in several common locations, including:
* /var/log: Contains various log files that record system events, services, and application messages. Important logs include syslog, auth.log, kern.log, dmesg, and logs for installed services like Apache or Nginx.
* /var/run: Contains process-related files and other system state files that can provide clues about what services and processes were running.
* /proc: A virtual filesystem providing a window into the kernel with details about system resources, hardware, and running processes.

## Linux Acquisition Tools

Linux systems come preloaded with frequently required tools, readily available across most distributions as they support routine system management tasks and facilitate forensic data collection. Examples of these tools include:
* dd for imaging.
* netstat for viewing network connections.
* grep for searching through files.
* find for locating files based on criteria such as modification date.

## Static Binaries for Linux

Unfortunately, certain tools are still missing in some distributions. In edge cases, a precompiled version of those tools can be obtained from static binary collections or statically compiled manually. Such binaries are the equivalent of Windows portable executables.

Note: Be cautious with using binaries from untrusted sources.

![Static Binaries for Linux](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/Static%20Binaries%20for%20Linux.png)

## File and Artifact Cloning

Aside from cloning entire drives, dd can also be used to acquire specific files, combined with pipes and nc (netcat), it can even be used to send files remotely. To copy a file over the network using this method, on the target system, execute:

![File and Artifact Cloning](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/File%20and%20Artifact%20Cloning.png)

And on the source system, execute:

![File and Artifact Cloning](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/File%20and%20Artifact%20Cloning%202.png)

## System Information

To obtain system information in a Linux system, you can use various command-line tools. Some of these include:

| Command | Description |
| :--- | :--- |
| uname -a | Provides a summary of system information, including kernel name, version, and architecture. |
| inxi -Fxz | Offers a comprehensive overview, including hardware, drivers, and other system components. |
| lsblk | Lists all block devices (like hard drives and removable media), along with their partitions and storage sizes. |

## Logged-In Users

Logged-in users can be viewed using the who or w commands; however, since Linux systems are frequently accessed remotely, it also makes sense to check access logs of services such as SSH.

## Running Processes

The ps command can be used to display information about active processes. By default, it shows processes for the current shell. Combine the right options to display more:

![Running Processes](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/Running%20Processes%202.png)

This command shows all running processes along with detailed information like user, PIO, CPU and memory usage, process start time, command, etc.

## Network Connections

Network connections in Linux can be retrieved like those of a Windows operating system.

![Network Connections](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/Network%20Connections%202.png)

## Journaling

Journaling, compared to previously mentioned information, is a special file system feature in Linux systems that keeps track of changes not yet committed. This is achieved by recording the intended changes in a data structure known as a "journal," which serves the purpose of recovering operations in case of a system crash. Journal entries can be viewed using the journalctl command.

## Consider the Real World Scenario

* As Linux treats almost everything as a file, what are potential implications for the team at FinanceFront Analytics in terms of data acquisition and analysis compared to Windows systems?
* How can the team at FinanceFront Analytics ensure the integrity and non-repudiation of digital evidence when using command-line tools in Linux, which may not have built-in logging or auditing capabilities like some Windows tools?

## Knowledge Check

Which command can be used in Linux to obtain a summary of system information, including kernel version?

A. dd

B. uname -a

C. lsblk

D. inxi -Fxz

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Which command in Linux is used to list all running processes with detailed information?

A. netstat -ano

B. ps -aux

C. lsblk

D. grep

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

The netstat -ano command is used exclusively in Windows for network connections.

<details><summary>Answer</summary>
  <pre>
  False - The netstat command is not exclusive to Windows; it is also available and commonly used in various Unix-like operating systems, including Linux.
  </pre>
</details>

## Summary

* Windows forensic investigations rely on specialized APIs and numerous commands, while Linux approaches everything as a file, providing consistency in system integration and interactions.
* Key locations for forensic artifacts in Linux include /var/log for logs, /var/run for PID files, and /proc for kernel details.
* Built-in tools in Linux like dd, netstat, grep, and find facilitate forensic data collection.
* Static binaries can be obtained for Linux distributions lacking certain tools, similar to portable executables in Windows.
* dd can be used in Linux for cloning drives, acquiring specific files, and remote file transfer. System information in Linux is accessible through commands like uname -a, inxi -Fxz, and lsblk.
* Logged-in users and running processes in Linux can be viewed with commands like who, w, and ps aux.
* Network connections are retrievable through commands like netstat -ano and net session, similar to Windows.
* Linux journaling tracks changes in a journal for recovery in case of system crashes, accessible via journalctl.

# Automating Live Forensics

## The Pressure of Live Forensics

The urgency to swiftly perform live forensics is driven by the need to contain threats and minimize damage. However, rushing can lead to human errors, such as overlooking critical data or contaminating evidence. Executing forensic processes manually under time pressure increases the risk of procedural mistakes, potentially compromising the investigation's integrity and the admissibility of evidence.

## Scripting and Automation

Automating the live forensic process using scripts can significantly reduce the risk of human error and ensure a consistent and repeatable collection of evidence, thereby enhancing the reliability of the investigation. Scripts can swiftly capture vital data while maintaining the integrity of the evidence, allowing for more efficient analysis and quicker decision-making in response to incidents.

## Choosing the Right Scripts

As mentioned, live forensics should focus on breaching the gap, not covering it all. During the preparation of the live investigation, think about what will need to be performed. Consider what information was gathered during the IR and what might have been missed. Consider what commands you would like to run and what artifacts might require a manual review; those should go into a script file.

## Community Scripts

In recent years, several tools have been popular and frequently used. While they are not under active development, they can still retrieve and analyze important artifacts:
* PowerForensics: A multitude of PowerShell scripts developed by the community for forensic purposes, including scripts like Get-ForensicFileRecord that can gather detailed file system metadata using PowerShell.
* Kansa: A modular incident response framework in PowerShell that enables the collection and analysis of forensic data. It includes a variety of scripts for gathering data from remote systems.

## Using the Attacker's Perspective

Once adversaries compromise a system, they often perform enumeration to discover users, installed applications, network resources, and system configurations, mapping the environment to identify further targets and expand their access. Similarly, a forensic investigator might replicate this enumeration process to understand the extent of the breach, assess the techniques used by the attackers, and identify the scope of potentially compromised assets.

## Enumeration Scripts

For both Linux and Windows systems, there are publicly available enumeration scripts and tools that can assist in gathering comprehensive system information:
* LinEnum: A script that performs a basic security audit to enumerate local information and suggest security improvements.
* J.A.W.S (Just Another Windows Enum Script): A PowerShell script designed for Windows enumeration that automates the process of gathering data for system and network analysis, aiding in the detection of security weaknesses.

## Consider the Real World Scenario

* In what ways can the use of community-developed scripts, such as PowerForensics and Kansa, enhance the efficiency and reliability of FinanceFront Analytics' live forensic investigation?
* Considering the tactic of using an attacker's perspective in live forensics, how can the team effectively utilize enumeration scripts to replicate this process and what are the potential benefits and challenges of this approach?

## Knowledge Check

What is a major risk when performing live forensics under time pressure?

A. Decreased efficiency in data collection.

B. Increased cost of investigation.

C. Risk of human error and contaminating evidence.

D. Limited availability of forensic tools.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

What is the primary benefit of automating live forensic processes using scripts?

A. Reducing investigation costs.

B. Enhancing the reliability of the investigation.

C. Completely eliminating the need for manual review.

D. Increasing the time required for investigation.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

The urgency in live forensics does not affect the integrity of the investigation.

<details><summary>Answer</summary>
  <pre>
  False - The urgency in live forensics can lead to rushed procedures and human errors, potentially compromising the integrity of the investigation by overlooking critical data or contaminating evidence.
  </pre>
</details>

## Summary

* Live forensics, performed under urgency, carries the risk of overlooking critical data or contaminating evidence due to human errors.
* Scripting and automation in live forensics reduce human error, ensuring consistent evidence collection and enhancing investigation reliability.
* Selecting the right scripts involves considering necessary commands and manual review requirements for the investigation.
* Community scripts like PowerForensics and Kansa are popular for forensic purposes, aiding in detailed data collection and analysis.
* Adopting an attacker's perspective in forensic investigations involves replicating enumeration processes to understand the extent of a breach and assess attacker techniques.
* Publicly available enumeration scripts, such as LinEnum and J.A.W.S, can assist with comprehensive system information gathering, security auditing, and detecting weaknesses.