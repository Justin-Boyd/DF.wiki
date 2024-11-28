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



## Obtaining System Information



## Information Gathering Commands



## Live Acquisition



## Logged-In Users



![Logged-In Users](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/Logged-In%20Users.png)



## Running Processes



![Running Processes](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/Running%20Processes.png)



## Recently Accessed Files



![Recently Accessed Files](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/Recently%20Accessed%20Files.png)



## Saving Registry Hives



![Saving Registry Hives](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/Saving%20Registry%20Hives.png)



## Network Connections



![Network Connections](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/Network%20Connections.png)



## DNS Cache



![DNS Cache](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/DNS%20Cache.png)



## USB Devices



## USB Device Classes

| Class Identifier | Device |
| :--- | :--- |
| 01h |  |
| 02h/0Ah |  |
| 03h |  |
| 06h |  |
| 08h |  |
| 09h |  |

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

A. Registry modifications

B. Installed software

C. Active network connections

D. Running services

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

a

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary



# Linux Live Forensics

## Windows vs Linux



## Linux Artifacts Locations



## Linux Acquisition Tools



## Static Binaries for Linux



![Static Binaries for Linux](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/Static%20Binaries%20for%20Linux.png)

## File and Artifact Cloning



![File and Artifact Cloning](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/File%20and%20Artifact%20Cloning.png)



![File and Artifact Cloning](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/File%20and%20Artifact%20Cloning%202.png)

## System Information



| Command | Description |
| :--- | :--- |
| uname -a |  |
| inxi -Fxz |  |
| lsblk |  |

## Logged-In Users



## Running Processes



![Running Processes](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/Running%20Processes%202.png)



## Network Connections



![Network Connections](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/Network%20Connections%202.png)

## Journaling



## Consider the Real World Scenario

* 

## Knowledge Check

a

A. dd

B. uname -a

C. lsblk

D. inxi -Fxz

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

a

A. netstat -ano

B. ps -aux

C. lsblk

D. grep

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

a

<details><summary>Answer</summary>
  <pre>
  False - 
  </pre>
</details>

## Summary



# Automating Live Forensics

## The Pressure of Live Forensics



## Scripting and Automation



## Choosing the Right Scripts



## Community Scripts



## Using the Attacker's Perspective



## Enumeration Scripts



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
  C
  </pre>
</details>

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

<details><summary>Answer</summary>
  <pre>
  False - 
  </pre>
</details>

## Summary

