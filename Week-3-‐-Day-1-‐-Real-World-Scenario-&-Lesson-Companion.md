# Scenario:

## Acquiring Volatile Information Before It Is Lost

As you lead FinanceFront Analytics’ forensic process, you're faced with the challenge of guiding your team through a comprehensive live forensics investigation. This phase is required to identify relevant artifacts and contain the potential breach that was detected.

You emphasize to your team the importance of live forensics and how it allows for capturing volatile data that would be lost if the systems were powered down. However, you also caution your team about the issues associated with live forensics. The risk of altering data on a live system is real and the appropriate steps must be taken to minimize this impact.

FinanceFront Analytics uses many systems, including Windows and Linux workstations, so you want the team to have knowledge of system commands and relevant tools for each. You want to ensure that your team is familiar with Sysinternals Suite and NirSoft utilities and their roles in safely obtaining system information, saving registry hives, and reviewing logged-in users and recently accessed files.

While handling this task, you will be required to:

* Identify and preserve volatile data from live systems, including running processes, network connections, and login sessions.
* Utilize tools such as Sysinternals Suite and NirSoft utilities to acquire crucial system information.
* Implement procedures to minimize the impact on live systems while conducting forensic analysis.
* Capture and analyze temporary files and clipboard data to gather evidence.
* Determine the logged-in users and examine the history of recently accessed files for irregular activities.
* Retrieve and interpret DNS cache and USB device history to trace back potential entry points of the breach.
* Compare and contrast forensics approaches for Windows and Linux systems, including specific artifact locations and acquisition tools.

## Task 1: Define the Dependencies

* What are the key factors that influence the scenario?
* What are the prerequisites required to understand the scenario?
* What are the main assumptions underlying the scenario?
* What external factors can affect the outcome of the scenario?

## Task 2: Assess the Needs

* What is the purpose of the scenario and what needs does it aim to address?
* What skills or knowledge are needed to successfully address the needs of the scenario?
* What resources are required to address the needs of the scenario and how can they be acquired?

## Task 3: Create an Implementation Plan

* What is the timeline for implementing the solution and why should you stick to this timeline?
* What ethical considerations must be taken into account when implementing the solution?
* How can the implementation plan be evaluated to determine whether the solution was effective in addressing the scenario?

# Lesson Companion

## Live Forensics

Use this lesson companion to help you retain and synthesize the information that is integral to your progress. As you engage with the lesson material alongside your instructor, take note of key points and extract pertinent details.

## On-site Forensics

1. What is live forensics and what does it focus on in digital investigations?
2. When is live forensics meant to be applied?
3. What technological developments contribute to the feasibility of live forensics today?
4. Why might live forensics still be applied despite technological advances?
5. List two benefits of conducting live forensics.
6. Why is live forensics considered valuable for systems with encryption or locked/logged-off states?
7. Name one drawback related to the dynamic nature of volatile data in live forensics.
8. Explain one challenge mentioned in reproducing evidence during live forensics.
9. What are the priorities in the decision tree for a virtual machine, a powered-on system, and a powered-off system?
10. Provide examples of live system artifacts that forensic investigators may analyze.
11. Why might clipboard data and unsaved documents be of interest during live forensics?
12. How does live forensics differ from memory forensics in terms of data extraction?
13. What is the primary focus of memory forensics?
14. Name two tools mentioned in the live analysis toolkit and briefly describe their purposes.
15. Why is a network traffic analyzer considered essential in live forensics?
16. Name one versatile suite of tools mentioned for live investigations.
17. Why is it mentioned that it's not always possible to predict what information will be important during a live investigation?
18. What impact does live forensics have on the system state and why is documentation crucial?
19. How can investigators minimize the impact of their actions during live forensics?
20. What are "portable executables" and why are they valuable in live forensic analysis?
21. What precaution must be taken when choosing portable executables for live forensic analysis?

## Windows Live Forensics

1. Why is Windows live forensics considered unique and what contributes to its complexity?
2. What are some proprietary file formats and system structures in Windows?
3. Why does analyzing these require specialized knowledge and tools?
4. What information should a forensic examiner record at the start of every live investigation?
5. How does obtaining system information help in a forensic examination?
6. List three useful commands mentioned for gathering information about a Windows system.
7. What type of information does each of these commands provide?
8. After recording system information, what artifacts should be collected during live acquisition?
9. Why is it important to save collected artifacts to removable drives or remote storage?
10. How can you list the accounts currently logged in or remotely accessed on a Windows device?
11. Why is this information useful in investigations?
12. What are the commands provided to collect information about running processes on a Windows system?
13. Why is it crucial to identify running processes during a forensic examination?
14. Using PowerShell, how can you list recently accessed files in a specific directory?
15. Why might investigators want to confirm recently accessed files?
16. How can you acquire a copy of the Windows Registry using the reg command?
17. Why might an investigator be interested in exporting specific registry hives?
18. What commands are mentioned to gather information about network connections on a Windows device?
19. Why is mapping network activity crucial in digital forensics?
20. How can investigators retrieve DNS cache records from a Windows system?
21. In digital forensics, why is tracing a user's internet activity using DNS cache relevant?
22. How can one retrieve a list of external devices connected to a Windows system?
23. Provide two examples of USB device classes and their corresponding identifiers.

## Linux Live Forensics

1. How does the process of interrogating a Windows system differ from that of a Linux system?
2. What challenges are mentioned regarding Windows system interrogation?
3. How does Linux treat various system components and what advantage does this approach offer?
4. Why is uniformity highlighted as a benefit in Linux compared to Windows?
5. Name two common locations in a Linux system where digital forensic artifacts can be found.
6. Provide examples of log files located in the /var/log directory.
7. Why are Linux systems equipped with frequently required tools for forensic data collection?
8. Name two examples of built-in Linux tools for forensic data collection.
9. In what situations might one need static binaries for Linux and how are they obtained?
10. What cautionary note is provided regarding the use of binaries from untrusted sources?
11. Explain how dd combined with netcat can be used for file cloning over the network.
12. List the commands for copying a file over the network using dd and netcat.
13. Name two command-line tools used to obtain system information in a Linux system.
14. What information does the uname -a command provide?
15. How can logged-in users be viewed in a Linux system and what alternative method is suggested?
16. Why is checking access logs of services like SSH mentioned in relation to logged-in users?
17. Which command can be used to display detailed information about active processes in Linux?
18. What information does the ps aux command provide?
19. Name two commands used to retrieve information about network connections in Linux.
20. How does the retrieval of network connections in Linux compare to Windows?
21. What is journaling and how does it function as a file system feature in Linux?
22. How can journal entries be viewed in Linux using a command?

## Automating Live Forensics

1. Why is there a sense of urgency in performing live forensics and what are the potential risks associated with rushing the process?
2. How can automating the live forensic process using scripts contribute to the reliability of an investigation and what benefits does it offer in terms of evidence collection?
3. What advice is given regarding the focus of live forensics and how does the preparation for a live investigation involve the use of scripts?
4. Name one popular community-developed tool mentioned for forensic purposes and briefly describe its functionality.
5. What actions do adversaries typically take after compromising a system and how can a forensic investigator use a similar approach for investigative purposes?
6. Provide the names of two publicly available scripts or tools, one for Linux and one for Windows, that can assist in gathering comprehensive system information during the enumeration process.