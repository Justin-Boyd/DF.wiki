# Understanding Digital Forensics

In the context of a cybersecurity incident, digital forensics involves collecting, analyzing, and reporting digital information from computer systems, networks, and storage devices to identify how an attack occurred and the extent of the damage and to assist in preventing future breaches. Digital forensics is not limited to handling incidents; rather, it encompasses a broad spectrum of activities beyond technical analysis, including investigating cybercrimes, fraud, and identity theft.

## The Legal Aspect of Digital Forensics

Digital forensics often involves legal processes, ethical considerations, and the application of investigative techniques to establish facts and evidence that can be used in a court of law to prosecute and adjudicate cybercriminals.

## Legal Restrictions

The legal aspects of digital forensics add a layer of complexity, requiring the adherence to stringent procedures for evidence collection, chain of custody, and analysis to ensure that the data can be admissible in court. This includes following laws and regulations regarding privacy, search and seizure, and ensuring non-repudiation so that findings are legally defensible and the rights of individuals are respected throughout the investigative process.

## Investigation Scope

Investigations may include both live and powered-off systems. In live digital forensics, investigators may interact with systems that are operational, aiming to understand the state of the system while the incident is still ongoing. Conversely, they can examine powered-off systems, where the focus shifts to analyzing evidence like computer hard drives, which contain much more data but are less prone to modifications.

## Digital Forensics Domains

Digital forensics encompasses diverse domains, with some being relevant to most cases, while others may apply selectively based on the specific circumstances of each case.
* Live Forensics: Involves analyzing active systems to obtain real-time, volatile data that could be lost upon shutdown, such as RAM contents or ongoing network traffic.
* Disk Forensics: Deals with extracting and analyzing data from storage media, such as hard drives and SSDs, to recover files, including those that have been deleted or tampered with.
* Network Forensics: Entails the monitoring and analysis of network traffic, both local and wide area, to detect and investigate suspicious activities or intrusions.
* Memory Forensics: Involves analyzing system memory dumps to uncover evidence of malware infections, user actions, and system processes at the time of the dump.

## Domains Related to Criminal Misconduct

In cases of criminal misconduct or fraud investigations, the investigation will cover additional domains that are more data-driven:
* Email Forensics: Concentrates on recovering and analyzing emails, including deleted emails, to trace the email origin, content, and transaction logs.
* Database Forensics: Focuses on investigating databases and their related logs to recover information and understand the sequence of database transactions.
* Social Media Forensics: Involves analyzing social media profiles and activities to gather evidence for cases involving cyberstalking, defamation, swatting, and others.

## Advanced Digital Forensics Domains

Digital forensics investigations may include more advanced aspects that require familiarity with specific tools, techniques, and expert knowledge. These include:
* Mobile Forensics: Focuses on retrieving data from mobile devices, including call logs, messages, and application data.
* Cloud Forensics: Pertains to investigating data stored in cloud services, requiring an understanding of cloud architectures, multi-tenancy, and jurisdictional laws.
* Malware Forensics: Involves dissecting malicious software to understand its origin, functionality, and potential impact on the infected systems.

## The Forensics Process

While the practices related to the digital forensics process are mostly similar, it is important to keep in mind that the process needs to be closely tailored to meet the legal standards of the jurisdiction in which the investigation is conducted, as different regions have varying laws regarding evidence handling, privacy, and surveillance.

## Digital Forensics in Incident Response

When viewing digital forensics in the scope of incident response, there is more uniformity thanks to frameworks constructed by SANS and NIST. In a publication titled "Guide to Integrating Forensic Techniques into Incident Response," NIST proposes a digital forensics framework for reviewing and investigating cyberattacks:
1. Collection
2. Examination
3. Analysis
4. Reporting

## The Four Steps of Applying Digital Forensics

1. Collection: Gathering digital evidence from various sources while ensuring its integrity and preventing any alteration or damage.
2. Examination: The initial review and assessment of collected digital evidence using forensic tools to establish its relevance and identify potential leads.
3. Analysis: The in-depth exploration and interpretation of the examined data to construct a comprehensive understanding of the digital evidence in the context of the investigation.
4. Reporting: The compilation of findings into a detailed and coherent report that documents the evidence and the investigative process, which can be presented in legal proceedings.

## Consider the Real World Scenario

* How can the digital forensics team at FinanceFront Analytics ensure adherence to legal and ethical standards during their investigation into the CypherClaw intrusion?
* Considering the diverse domains of digital forensics, which specific domains should the FinanceFront Analytics team prioritize to effectively uncover the full scope of the breach and how might these choices impact the investigation?

## Knowledge Check

What is the primary focus of digital forensics in cybersecurity?

A. Identifying and mitigating system vulnerabilities.

B. Ensuring the integrity and security of compromised data.

C. Analyzing and interpreting electronic evidence for legal purposes.

D. Capturing snapshots of digital assets for later analysis.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

What is the first step in the NIST digital forensics framework?

A. Analysis

B. Reporting

C. Examination

D. Collection

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

Digital forensics is solely concerned with technical analysis and does not cover legal or ethical considerations.

<details><summary>Answer</summary>
  <pre>
  False - Digital forensics encompasses technical analysis as well as significant legal and ethical considerations, such as adherence to laws regarding evidence handling.
  </pre>
</details>

## Summary

* Digital forensics in cybersecurity focuses on collecting, analyzing, and reporting digital information to identify and prevent cybersecurity breaches.
* The broad spectrum of digital forensics encompasses activities beyond technical analysis, including cybercrime investigations, fraud, and identity theft.
* Legal aspects in digital forensics involve legal processes, ethical considerations, and establishing legally admissible evidence.
* Legal restrictions in digital forensics demand strict adherence to procedures for evidence collection, chain of custody, and analysis.
* The scope of investigation in digital forensics includes both live (operational systems) and powered-off systems (like hard drives).
* Domains of digital forensics cover live, disk, network, and memory forensics.
* Additional domains for criminal misconduct include email, database, and social media forensics.
* Advanced domains in digital forensics include mobile, cloud, and malware forensics.
* The forensic process and legal standards must be tailored to meet jurisdiction-specific legal standards.

# Evidence Collection

The primary purpose of the collection phase in digital forensics is to identify, acquire, and preserve digital evidence in a manner that maintains its integrity, ensuring it's admissible in a court of law or suitable for further investigations.

## Collection Overview

Collection typically occurs after an incident has been identified and there is some information about the involved systems. The CSIRT can perform an initial collection of incident-related artifacts during the IR. In contrast, a more systematic gathering of data from various digital sources, such as hard drives, mobile devices, and cloud storage, will be conducted by a dedicated forensics team.

## Data Integrity

The main concept distinguishing a forensic investigation from a non-forensic investigation is the focus on preserving the data's integrity. Evidence must be collected in a "forensically sound" manner that does not affect the integrity of the device or source from which it is being collected.

## The Collection Process

Similar to incident response, a successful evidence collection process also starts before the actual acquisition of evidence.
1. Identification: Identification of all potential sources of evidence relevant to the case.
2. Preparation: Assembling tools and resources and preparing the collection plan.
3. Acquisition: Copying or imaging digital evidence from its original source.
4. Preservation: Securing the collected evidence to prevent alteration.
5. Documentation: Recording the details of the collection process, including a chain of custody.

## Which Evidence to Collect?

The scope of the investigation defines what evidence needs to be collected, the relevance of the data to the incident in question, and the legal authority under which the collection is conducted. Consider:
* The value of data sources.
* The priority of volatile data.
* The effort required.

## Before Collecting Evidence

* Identification of data sources: Identifying which data sources may hold relevant information for an investigation.
* Acquisition tools selection: Choosing the right tools, software, and methods for collecting the evidence efficiently.
* Confirmation of legal authority: Verifying the legal permissions required to collect evidence while preserving its legitimacy for court use.
* Preparation for documentation: Outlining the steps to accurately record the evidence-gathering procedure.

## Approaching Collection

The approach and choice of tools can vary based on specific needs, the types of devices involved, the nature of the incident, and the legal context in which the collection occurs.
* Volatile data collection: Capturing transient system information, like RAM contents, from operational systems to prevent data loss upon shutdown.
* Forensic image creation: Producing a precise, byte-for-byte replica of storage device data through forensic imaging.
* Network device data collection: Acquiring network-related information from network devices, including logs and configurations.

## Forensic Imaging

The most common collection procedure in digital forensics is called forensic imaging. Forensic imaging refers to the process of creating a complete and exact copy of a digital storage device or piece of data in a way that ensures the original source will not be altered during an investigation. This digital clone or image provides a snapshot of the device and can be used for further extraction of evidence.

## Types of Forensic Imaging

There are several types of forensic imaging:
* Disk-to-Image File: Creating a forensic image of a disk, where all the contents are copied to a file or set of files.
* Disk-to-Disk Copy: Instead of copying to an image file, this method copies the contents of one disk directly to another, creating a clone.
* Logical Acquisition: Rather than copying the entire disk, this method only captures the files and folders visible to the operating system, often leaving out unallocated space or deleted files.
* Sparse Acquisition: A selective imaging process that focuses on areas of the file system with actual data, avoiding free space for efficiency.
* Remote Imaging: Creating a forensic image of a disk over a network, which is useful when physical access to the device is impossible.

## Tools of Forensic Imaging

* Imaging Software: Tools like FTK Imager or dd (a Unix command-line utility) are considered the industry standard and support most imaging types for data storage devices without altering the original evidence.
* Write Blockers: To maintain data integrity during the process, imaging tools should always be used with devices that prevent the modification of the source media.
* Dedicated Devices: Professional forensic teams utilize dedicated cloning stations, such as Logicube's Falcon, which further streamline the imaging process, support one-to-many imaging, and reduce the risk of malfunction during the imaging process.

## Capture Formats

* Raw Format: This creates a sector-by-sector copy of the storage medium, capturing all data, including empty sectors and slack space, without any metadata or structure.
* Proprietary Formats: Produced by specific forensic software, this type typically includes metadata or compression to minimize storage space, such as EnCase's E01 or AccessData's AD1.
* Advanced Forensic Format (AFF): An open and extensible format that can include compression and encryption, it is designed to store disk images and associated metadata.

## Image Capture Pros and Cons

| Advantages | Disadvantages |
| :--- | :--- |
| Provides an exact copy of the evidence. | Sometimes, only a partial capture is possible. |
| Can be used as a backup for the evidence. | Takes time to create a state capture. |
| Artifacts can be extracted from the capture. | If the evidence was encrypted at the time of the capture, the resulting image will also be encrypted. |
| All file details can be viewed in tables for simplified analysis. | Analysis experience differs from the typical inspection of data on a computer. |

## Imaging Recommendations

* Choose the right capture format for the investigation.
* Always capture to an external source.
* Use sterilized, blank media for acquisition.
* Complete memory acquisition before drive acquisition.
* Document the capture properly.

## Forensic Imaging Using FTK

1. Launch FTK Imager and navigate to File > Create Disk Image to select the source you want to image, such as a physical or logical drive.
2. Choose the destination for the image file, select the desired image format (like E01 ), and configure other settings, including compression.
3. Carefully review all settings before starting the imaging process. FTK Imager will create an exact copy of the source.

![Forensic Imaging Using FTK](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week2/Forensic%20Imaging%20Using%20FTK.png)

## Consider the Real World Scenario

* Considering the scenario at FinanceFront Analytics, what are the specific challenges in capturing volatile data and how might these impact the overall investigation?
* How do legal considerations influence the selection of data sources and collection methods in a digital forensics investigation, particularly in a case with potential malware intrusion by CypherClaw?

## Knowledge Check

What distinguishes a forensic investigation from a non-forensic investigation?

A. The investigation speed.

B. The focus on preserving data integrity.

C. The complexity of tools used.

D. The number of investigators involved.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Forensic imaging ensures that the original data source is not altered during the imaging process.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

Remote imaging is not considered a viable method for forensic imaging.

<details><summary>Answer</summary>
  <pre>
  False - Remote imaging is indeed a viable method in forensic imaging, especially useful when physical access to the device is not possible.
  </pre>
</details>

## Summary

* The collection phase in digital forensics focuses on identifying, acquiring, and preserving digital evidence with integrity.
* After incident identification, CSIRTs and forensic teams gather data from various sources.
* Unlike non-forensic investigations, preserving data integrity is crucial in forensic investigations.
* The evidence collection process involves identification, preparation, acquisition, preservation, and documentation.
* The investigation scope defines the need to collect evidence, relevance, and legal authority.
* Data sources, tools, legal authority confirmation, and documentation preparation are essential before collecting evidence.
* The collection approach depends on needs, device types, incident nature, and legal context, including volatile data collection and forensic imaging.
* Forensic imaging creates an exact digital clone of storage devices without altering the original source.
* Forensic imaging includes disk-to-image file, disk-to-disk copy, logical acquisition, sparse acquisition, and remote imaging.
* Tools for forensic imaging include software like FTK Imager, write blockers, and dedicated devices.
* Forensic imaging has advantages and disadvantages, such as exact evidence replication and challenges with encrypted evidence.

# Volatile Artifacts

## Volatile Evidence

Volatile data refers to information stored in memory or other temporary storage that is lost when a computer is powered off or restarted. Volatile data includes system data, active network connections, running processes, and logged-in users. It is vital for incident response and forensic analysis as it provides insights into the system's state during an incident.

## What Resides in Volatile Memory

Volatile memory, such as RAM (random access memory), is used by a computer to store data actively being worked on or processed, allowing for quick access and manipulation by the CPU. This temporary storage enables the system to retrieve and use information rapidly, which is essential for the efficient operation of applications and the operating system.

## Memory Dumping

Memory dumping is the process of capturing the contents of the system's volatile memory (RAM) to a file. The objective of dumping the memory is to preserve this transient information, which is lost when the system is powered off. Once in a static state, the investigator can extract running processes, active network connections, and potentially unencrypted data from the memory and analyze it.

## Tools for Volatile Data Collection

In Windows, memory imaging tools, such as FTK Imager or DumpIt, can securely collect data stored in a system's RAM. In Linux systems, memory captures are more complex and might be substituted for a live investigation as they require more expert knowledge and loading specific kernel modules to dump the memory.

## Data Sources

* Random Access Memory (RAM): A form of computer memory typically used to store working data and machine code.
* Swap Space: A portion of a hard drive used by Linux and Unix systems designated to simulate extra RAM, used when the physical RAM is full.
* Hibernation File: A file used by systems in hibernation mode to save the current state of the operating system and running applications to the hard drive.
* Page File: A space on the hard drive used by Windows as virtual memory to extend the system's RAM by storing infrequently accessed data from RAM.

## Memory Artifacts

When dumping memory, the resulting dump will often be one of the following artifacts:
* Memory Dump: A file containing a copy of the contents of a computer's RAM captured at a specific point in time.
* Crash Dump: A record of the system's memory at the moment of a system crash, often used for diagnosing and troubleshooting the reasons for the crash.

In circumstances where using memory dumping tools is impractical due to restrictions, using a system crash to generate a dump might be a sufficient alternative.

## Memory Dumping Recommendations

If dumping tools are available, memory dumping is often a straightforward process without significant complications.
* Avoid unnecessary interaction with the target system to prevent altering memory contents.
* Insert the USB drive into the target system and run the memory acquisition tool.
* Observe the dumping process for any errors or interruptions.
* Once the dump is complete, verify, label, and document the artifact.

## Memory Dumping Using FTK

* Open FTK Imager and go to File > Capture Memory to begin the memory capture process.
* Specify the destination where the memory dump file will be saved. Choose a location with enough space to store the memory image.
* Confirm the settings. Before proceeding, make sure the destination and other options are correctly set.
* Start the memory capture. FTK Imager will begin to dump the system's memory, creating an exact copy.

![Memory Dumping Using FTK](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week2/Memory%20Dumping%20Using%20FTK.png)

## Consider the Real World Scenario

* What are the main challenges faced when conducting memory dumping in a high-pressure scenario like the one at FinanceFront Analytics and how can these challenges impact the integrity of the forensic investigation?
* Considering the variety of operating systems (Windows, Linux, etc.) in use at FinanceFront Analytics, how does this diversity impact the forensic team's approach to collecting volatile data?

## Knowledge Check

What is volatile data?

A. Data permanently stored on a hard drive.

B. Information stored in memory that is lost when a computer is powered off.

C. Data backed up on external devices.

D. Files permanently deleted from a computer.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

What is a memory dump?

A. A process to delete unnecessary files from RAM.

B. A technique to permanently store data from RAM.

C. A tool to enhance RAM performance.

D. A file containing a copy of a computer's RAM.

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

Linux/Unix systems use swap space, while Windows uses a page file, both of which are portions of the hard drive that simulate extra RAM.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Volatile data is critical in forensic analysis, providing insights into a system's state during an incident.
* Volatile memory, like RAM, is essential for the operation of applications and the operating system.
* Memory dumping captures volatile memory contents to a file, preserving transient information.
* Tools like FTK Imager and DumpIt are used for memory collection on Windows systems, while Linux systems have more complex requirements.
* Data sources include RAM, swap space, hibernation files, and page files.
* Types of dumps include memory dumps and crash dumps.
* Memory dumping recommendations emphasize minimal interaction with the target system and careful documentation.
* The FTK Imager process for memory dumping is straightforward, involving destination specification and observation for errors.

# Evidence Preservation

## The Importance of Documentation

Documenting the collection of digital evidence is essential to maintain the integrity of the evidence and to ensure the chain of custody is preserved to allow for its admissibility in legal proceedings. Detailed documentation also provides a clear audit trail that allows other investigators to understand the steps taken and replicate the process, ensuring the transparency and reliability of the forensic investigation.

## Tools for Documentation

* Note-taking equipment: Digital voice recorders or note-taking apps for recording observations and thoughts during the collection.
* Cameras: Cameras or smartphones for taking photographs of the evidence and the scene.
* Documentation templates: Chain of custody forms to document the evidence-handling process.

## Chain of Custody

A chain of custody (CoC) in digital forensics is a chronological document that records the sequence of custody, control, transfer, analysis, and disposition of physical and electronic evidence. This legal aid plays a critical role in maintaining the integrity of evidence by meticulously tracking its handling and storage, starting from collection and continuing through its presentation in court.

## Question for CoC

The CoC should detail the answer to all possible questions:

| Why? | Why was the evidence accessed? (Example: to make a copy) |
| :--- | :--- |
| Where? | Where was the evidence accessed? |
| What? | What evidence was accessed? (Example: disk image) |
| When? | When was the evidence accessed? |
| Who? | Who handled the evidence? |
| How? | How was the evidence handled? (Example: disk imaging procedure) |

## Verification of Captured Evidence

A critical part of any collection is the isolation and preservation of digital evidence in its original state. Preserving evidence helps the investigation and the legal process that may follow. A common example of preservation is through hashing the forensic evidence. Hashing both the captured source and the captured image can verify a file's authenticity.

## Risks to Consider during Collection

* Incomplete collection: Failing to identify and collect all relevant data sources can result in incomplete evidence and can potentially compromise the investigation.
* Loss of volatile data: Failure to properly collect volatile data (such as RAM contents) before powering off a device can result in the loss of potentially critical evidence.
* Alteration of evidence: Inadvertent modification of metadata or file contents during collection, which can occur if improper tools or techniques are used.
* Data corruption: Risk of data becoming corrupted during the imaging process due to hardware or software failures.
* Time constraints: Working under tight timelines may lead to rushed collections, increasing the risk of errors.

## Legal Risks

* Breach of privacy: Improper access to or collection of data that falls outside the scope of the investigation or legal authority could lead to privacy violations.
* Chain of custody issues: Failing to maintain a clear and unbroken chain of custody can result in evidence being deemed inadmissible in legal proceedings.
* Jurisdictional overreach: Collecting data from jurisdictions where the investigating body does not have legal authority can lead to legal complications.

## Consider the Real World Scenario

* What specific strategies could be employed to mitigate the risk of chain of custody issues in a high-pressure, fast-paced investigation like the one at Finance Front Analytics?
* In light of the legal risks outlined, how should the team at Finance Front Analytics approach the challenge of collecting data that might be stored in multiple jurisdictions, especially when considering international privacy laws?

## Knowledge Check

What is the primary purpose of documenting digital evidence collection?

A. To provide training material for new investigators.

B. To maintain the integrity of the evidence and ensure admissibility in legal proceedings.

C. To create a backup of the evidence.

D. To make the investigation process more time-consuming.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

What does a chain of custody document include in digital forensics?

A. The cost of the investigation.

B. The sequence of custody, control, transfer, analysis, and disposition of evidence.

C. The digital footprint of the investigator.

D. The technical specifications of the evidence.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

In digital forensics, maintaining a robust chain of custody is less important than collecting all relevant data.

<details><summary>Answer</summary>
  <pre>
  False - While collecting relevant data is important, maintaining a robust chain of custody is equally critical to ensure the admissibility of evidence.
  </pre>
</details>

## Summary

* Documenting digital evidence collection for integrity and admissibility is essential in digital forensics.
* Tools for documentation include digital voice recorders, cameras, and chain of custody forms.
* The chain of custody is vital for tracking evidence from collection to court.
* Verification of evidence integrity through methods like hashing.
* Some of the risks that arise during evidence collection include loss of data, alteration, or corruption.
* Legal risks include privacy breaches, chain of custody issues, and jurisdictional overreach.