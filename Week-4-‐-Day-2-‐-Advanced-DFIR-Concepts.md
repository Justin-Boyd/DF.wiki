# Memory Forensics

## Memory Analysis

Memory analysis is pivotal in digital forensics for uncovering evidence of malware activity, user actions, and system states not evident in disk-based artifacts. It's also used for investigating advanced persistent threats (APT) and rootkits that might only reside in memory and not on disk.

## Memory Forensics Famous Cases

Over the years, memory forensics has been used to research and understand notorious malware:
* Stuxnet: Stuxnet was a highly sophisticated computer worm discovered in 2010. It was known for targeting and causing substantial damage to Iran's nuclear program and it was notable for its ability to manipulate industrial control systems.
* Zeus: Zeus, also known as Zbot, was a Trojan horse malware package that ran on versions of Microsoft Windows and was known for carrying out financial theft by capturing banking information through keystroke logging and form grabbing.
* Cridex: Cridex was a form of financial malware that targeted Windows users, primarily through phishing emails, and was designed to steal banking credentials and other personal information for fraudulent activities.

## Analysis Frameworks

There are a few analysis frameworks, the most notable being Volatility, that provide tools and environments for performing in-depth analysis of memory dumps, supporting a range of plugins and scripts to extract and analyze various types of data from captured memory images.

## Memory Forensics Challenges

Memory forensics is considered one of the most complex and challenging areas in digital forensics due to the volatile and transient nature of data in RAM. The complexity is compounded by the need to understand and interpret a vast array of constantly changing data structures and the intricacies of different operating systems, making it a highly specialized field requiring advanced technical expertise.

## Starting with Memory Forensics

Despite the complexities of memory analysis, it is possible to extract some artifacts in a fairly simple manner using frameworks like Volatility, including:
* Processes
* DLL and handles
* Active network connections
* Code injection
* Rootkits
* Executables loaded in the memory

## Volatility

Volatility is an open-source tool for memory forensics that helps analysts investigate and extract information from a computer's volatile memory (RAM). It allows professionals to examine running processes, active network connections, and other system artifacts to identify suspicious or malicious activity in a digital investigation.

## Profile Identification

Before getting started with memory forensics, it is necessary to determine the specific operating system and hardware configuration of the system from which the memory dump was taken. This will affect the ability to correctly interpret the memory data.

## KDBG for System Profiling

Volatility uses a special memory block called Kernel Debugger Block (KDBG) to identify the version and configuration of the operating system in a memory dump.

## Interaction with the Memory

During the memory investigation, it is recommended to use the built-in plugins, which were created to uncover hidden processes, detect malware, and disclose the system's behavior during an incident. Advanced users may use Volshell, which provides more granular control over the inspected data.

Memory Formats

Some of the memory formats, such as crash dump, hibernation file, VirtualBox core dump, or VMware snapshot, cannot be read directly. They will require conversion before they can be analyzed.

## Memory Format Conversion

1. Identify the dump format.
2. List available plugins:

![Memory Format Conversion](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Memory%20Format%20Conversion.png)

3. Choose the profile for the OS version.
4. Convert the dump:

![Memory Format Conversion](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Memory%20Format%20Conversion%202.png)

5. Analyze the converted data using Volatility plugins.

## Consider the Real World Scenario

* How might the application of memory forensics in the FinanceFront Analytics scenario reveal more subtle forms of malware that traditional methods might miss?
* Given the complex and volatile nature of data in RAM, what can be done to ensure accurate and effective memory analysis, especially in identifying hidden malware?

## Knowledge Check

What does Volatility primarily assist with?

A. Password recovery

B. Memory dump analysis

C. Data encryption

D. Network security

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

What is a major challenge in memory forensics?

A. The stable nature of data in RAM

B. The small size of RAM data

C. The volatile and transient nature of data in RAM

D. The unchanging data structures in RAM

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Memory forensics can only be conducted by experts with many years of experience.

<details><summary>Answer</summary>
  <pre>
  False - While complex, frameworks like Volatility make certain aspects of memory forensics accessible for less experienced users.
  </pre>
</details>

## Summary

* Memory analysis uncovers hidden malware activity and user actions.
* Notable malware cases like Stuxnet, Zeus, and Cridex have been studied using memory forensics.
* Frameworks like Volatility facilitate memory dump analysis.
* Memory forensics is complex due to volatile RAM data and diverse OS data structures.
* Identifying the system's OS and hardware is a prerequisite for memory forensics.
* KDBG is crucial for OS version identification in memory dumps.
* Memory dumps often need format conversion before analysis with tools like Volatility.

# Memory Examination

## VM Metadata

In virtualized environments, VM metadata includes information about the virtual machine, such as state, configuration, and history, which can provide context and additional insights during a forensic investigation of a virtualized system. For some virtualization platforms like VMware, the information can be extracted using a single command. Other platforms, such as VirtualBox, will require more complex operations.

![VM Metadata](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/VM%20Metadata.png)

## Network Connections

A memory dump will contain networking information that can be used to identify active connections, open ports, and network activity at the time of the memory snapshot.

![Network Connections](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Network%20Connections.png)

![Network Connections](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Network%20Connections%202.png)

## Sockets

In memory forensics, examining socket information can reveal details about network sockets in use, including the state of network connections and the applications using them.

![Sockets](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Sockets.png)

![Sockets](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Sockets%202.png)

## Environmental Variables

Analyzing environmental variables in a memory dump helps to understand the runtime environment of processes, including paths, settings, and configurations, which can be manipulated by malware to alter system behavior.

![Environmental Variables](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Environmetal%20Variables.png)

![Environmental Variables](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Environmetal%20Variables%202.png)

## Registry Keys

In memory forensics, examining registry keys involves analyzing the state of Windows registry settings in memory, which can reveal configuration changes, auto-start entries, and other modifications indicative of system tampering or persistence mechanisms.

![Registry Keys](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Registry%20Keys.png)

![Registry Keys](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Registry%20Keys%202.png)

## Command-Line Data

Command-line data analysis in memory forensics focuses on extracting and examining command-line arguments and associated data, which can provide context about process execution, user actions, and potentially malicious commands.

![Command-Line Data](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Command-Line%20Data.png)

## Other Volatility Plugins

Volatility provides a range of additional plugins that refer to specialized tools, each designed to extract and analyze specific types of data or artifacts from memory dumps:
* evtlogs
* getsids
* iehistory
* modscan

## Volatility Workbench

Volatility Workbench is a graphical user interface (GUI) for the Volatility memory forensics framework, designed to simplify the process of conducting memory analysis. It provides an intuitive interface for users to quickly and efficiently load memory dumps, select appropriate profiles, run various Volatility plugins, and view the results, making memory forensic analysis more accessible, especially for those less comfortable with command-line tools. The only downside of Volatility Workbench is that it might not load some of the plugins.

## Consider the Real World Scenario

* How can analyzing active connection data at FinanceFront Analytics help differentiate between normal and suspicious network activities associated with the attack?
* Considering the potential limitations of Volatility Workbench in loading certain plugins, how should the incident response team at FinanceFront Analytics adapt their strategy to ensure comprehensive memory analysis?

## Knowledge Check

What can be revealed by examining socket information in memory forensics?

A. Only the network connection status

B. Only the applications using the network sockets

C. The network connection status and applications using them

D. Only the IP addresses involved

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

What can be analyzed using the 'dumpkey' and 'printkey' plugins in Volatility?

A. Network connections

B. Environmental variables

C. Command-line data

D. Registry keys

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

Volatility Workbench provides a graphical user interface for memory forensics and simplifies the process of conducting memory analysis.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* VM metadata in virtualized environments includes state, configuration, and history, aiding in forensic investigations.
* Memory dumps contain networking information like active connections, open ports, and network activity.
* Socket information in memory forensics reveals details about network sockets and their usage.
* Analyzing environmental variables in memory dumps provides insights into the runtime environment of processes.
* Examining registry keys in memory forensics involves analyzing the state of Windows registry settings.
* Command-line data analysis in memory forensics focuses on extracting command-line arguments and related data.
* Volatility offers various plugins for specialized data extraction and analysis from memory dumps.
* Volatility Workbench is a GUI for the Volatility framework, streamlining memory analysis, with some plugin loading limitations.

# Process Forensics

Since a memory dump provides a snapshot of all the running processes at the time of capture, it offers decent capabilities to perform process examination and retrieve related artifacts. While similar investigations can be performed live on a system, they will likely introduce some modifications to the system.

## Goals of Process Forensics

The goal of process forensics is to analyze and understand the processes running on a system at the time of memory capture, identifying malicious or anomalous processes and understanding their impact on the system.

## pslist and pstree

* pslist is a plugin utilized in memory analysis tools like Volatility; it enumerates active processes contained within a memory dump.
* pstree shows the processes in a tree structure, highlighting parent-child relationships, which aids in understanding process hierarchies and potential process hiding techniques.

## Legitimate Process Tree

A legitimate process tree in memory analysis represents the hierarchy of normal, safe processes and their relationships, as expected in a healthy system, serving as a baseline for identifying anomalies. For example, svchost.exe must be executed under services.exe.

![Legitimate Process Tree](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Legitimate%20Process%20Tree.png)

## Suspicious Process Tree

A suspicious process tree in memory forensics refers to a process hierarchy that shows unusual or unexpected parent-child relationships, orphaned processes, or processes known to be associated with malicious activities. In the case of Stuxnet, the malware created processes with illegitimate parent process IDs (PPIDs).

![Suspicious Process Tree](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Suspicious%20Process%20Tree.png)

## Process Dumping

Process dumping in memory forensics involves extracting the executable of a particular process from the memory dump for detailed analysis, which can be analyzed or reverse engineered.

![Process Dumping](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Process%20Dumping.png)

![Process Dumping](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Process%20Dumping%202.png)

## Dumping DLL

In some cases, adversaries will not inject an entire executable but only a specific DLL. Volatility allows the extraction of dynamic-link libraries from a process's memory space. These dynamic-link libraries are used to analyze the libraries a process is using, which can reveal hidden or injected malicious code.

![Dumping DLL](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Dumping%20DLL.png)

![Dumping DLL](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Dumping%20DLL%202.png)

## File Dumping

The memory can also include documents, executables, or temporary files, providing insights into what was being used or executed at the time of capture.

![File Dumping](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/File%20Dumping.png)

These can also be extracted using the dumpfiles command.

## Consider the Real World Scenario

* How can the analysis of process trees in memory dumps be effectively utilized to distinguish between legitimate and malicious activities in the context of FinanceFront Analytics' recent cyber incident?
* In what ways can DLL and file dumping techniques enhance our understanding of the hidden malware potentially present in FinanceFront Analytics' systems?

## Knowledge Check

Which Volatility plugin is used to list active processes in a memory dump?

A. filescan

B. procdump

C. pslist

D. dlldump

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

How can a suspicious process tree be identified in memory forensics?

A. By finding high CPU usage processes

B. Through unusual parent-child relationship

C. By identifying system-critical processes

D. Based on the number of processes running

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

pstree in Volatility is used to show processes in a tree structure.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Process forensics aims to identify and understand processes during memory capture, focusing on detecting malicious activities.
* pslist lists active processes in memory dumps, while pstree shows these in a tree structure to reveal process hierarchies.
* Legitimate process trees indicate normal system operations, serving as a baseline for identifying suspicious activities.
* Suspicious process trees are identified by unusual process relationships, often indicating potential security threats.
* Process dumping extracts executables for detailed analysis, aiding in discovering hidden malicious code.
* DLL dumping helps in analyzing process libraries to detect injected malicious code.
* File dumping provides insights into the active contents and operations during memory capture.