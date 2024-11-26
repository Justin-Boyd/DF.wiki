# Introduction to DFIR

Digital forensics and incident response (DFIR) is a field that merges the principles of cybersecurity and forensic science to investigate incidents, examine digital evidence, and respond to them in a manner that aims to minimize their impact while preventing future risks. The fundamental objective of DFIR is to identify and deter cyberattacks, as well as to assist in the prosecution of cybercriminals by providing digital evidence.

## Incident Response

The incident response (IR) part of DFIR refers to the structured methodology of managing security incidents and minimizing damage, recovery time, and costs. While the term "DFIR" might suggest that IR is second in the order, preparing and responding to an incident is required before conducting digital forensics.

## Digital Forensics

The digital forensics (OF) part of DFIR refers to collecting, preserving, and analyzing electronic evidence related to digital incidents or cybercrimes. Digital forensics is often applied to data collected during or after an incident response, resulting in the combined discipline. However, OF practices can be used in cases other than incident handling.

## Formailzation of Digital Forensics

Initially, digital forensics was viewed as a standalone field focused on recovering lost or deleted data. It later evolved to include investigating digital fraud and misconduct. In the late 1990s, as digital crimes became more sophisticated, law enforcement agencies and the private sector began developing methodologies and tools to conduct digital forensics. The formation of professional organizations and the publication of frameworks and standards started to formalize the discipline as it is known today.

![Formailzation of Digital Forensics](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week1/Formalization%20of%20Digital%20Forensics.png)

## Rise of Incident Response

During the 2000s, with the escalation of cyberthreats and high-profile breaches, organizations started to adopt an incident response mindset to manage and mitigate cybersecurity incidents in real time, not after they occur. Today, OF and IR have become integral parts of organizational cybersecurity strategies.

## Maturation and Specialization

The field has significantly matured from the 201 Os forward with specialized tools, techniques, and standardized practices. Over the years, communities, conferences, and knowledge-sharing platforms have emerged to address new challenges imposed by mobile devices, lo T, and cloud computing.

## The Proper Time for DFIR

DFIR should be viewed as an ongoing effort that takes place before, during, and after an incident. Having a robust incident response plan is crucial for detecting and responding to potential breaches, especially considering that attacks can linger undetected for six months or longer. Once an incident is detected, digital forensics should be applied to uncover insights that can be used to remediate the threat and strengthen the organizational defenses against future attacks.

## Incident Timeline

![Incident Timeline](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week1/Incident%20Timeline.png)

## Incident Response vs Digital Forensics

| Aspect | Incident Response (IR) | Digital Forensics (DF) |
| :--- | :--- | :--- |
| Focus | Identifying, managing, and mitigating active security threats. |  Analyzing digital evidence to understand ongoing/past events. |
| Goal | Contain and recover from incidents with minimal time and cost. | Uncover, interpret, and preserve digital evidence. |
| Phase | Pre-incident to post-incident. | Mostly post-incident. |
| Tools | Incident management platforms and intrusion detection systems. | 
| Key Skills | Problem solving, communication, technical skills. | Analytical, attention to detail, technical skills, legal knowledge. |
| Time Sensitivity | Highly time-sensitive, swift action required. | Less immediate, thorough analysis is prioritized. |

## Consider the Real World Scenario

* Is FinanceFront Analytics more likely to prioritize digital forensics or incident response?
* How could the cybersecurity team at FinanceFront Analytics leverage incident response frameworks if there are no current DFIR processes in the organization?

## Knowledge Check

What is the primary focus of digital forensics (DF)?

A. Preventing cybersecurity incidents.

B. Managing and mitigating active security threats.

C. Analyzing digital evidence to understand past events.

D. Rapidly containing and recovering from incidents.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

At what stage of a security incident is incident response (IR) critical?

A. Pre-incident only.

B. Post-incident only.

C. Pre-incident to post-incident.

D. None of the above.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

## Summary

* DFIR combines cybersecurity and forensic science to manage digital incidents.
* Digital forensics involves the recovery and analysis of electronic evidence post-incident.
* Incident response involves managing and mitigating threats before, during, and after an incident.
* DFIR became critical to organizational cybersecurity strategies as digital crime increased.
* Digital forensics evolved from data recovery to the investigation of digital fraud and misconduct.
* DFIR is a continuous process that is crucial for preparing, detecting, and responding to cyber incidents.

# DFIR Case Studies

## Facing an Incident

When an organization encounters a cybersecurity incident, the following questions are likely to be asked:
* What is the scope of the incident and which assets are affected?
* Have any data breaches occurred and which data was compromised?
* Is the incident ongoing and are there still threat actors within the network?
* How were the attackers able to infiltrate the network or systems?
* What are the legal implications of the incident?

While these might be good questions, they focus more on understanding the incident itself rather than how to resolve it.

## DFIR Considerations

Questions related to resolving incidents are different, and most importantly, they should be asked before an incident happens:
* Who needs to be involved in the incident response team and are their roles and responsibilities clearly defined?
* Which communication channels should be used to coordinate response efforts?
* What forensic evidence can be collected and should it be preserved?
* Will isolating and investigating affected systems affect or disrupt business-critical operations?
* Do any external entities (law enforcement, cybersecurity firms, legal teams) need to be involved?

An organization that has the answers to these questions is more likely to handle an incident successfully.

## Analyzing Incidents

The following section outlines typical incidents as a starting point for an open discussion aimed at ideating possible solutions. The considerations, recommendations, or actions will likely vary depending on the circumstances of the incident.

## Case 1: A Data Leak Incident

A data leak occurred in which sensitive customer information was publicly disclosed through an unsecured server.

Would these artifacts be relevant?
* Access logs.
* Data export logs.
* Configurations of the compromised server.

Would these actions be relevant?
* Secure the exposed data.
* Analyze logs for unauthorized access.
* Notify affected individuals.

## Case 2: A Social Engineering Incident

An employee was tricked into giving away login credentials to a phishing site masquerading as a legitimate company service.

Would these artifacts be relevant?
* Employee emails.
* The employee's workstation.
* Network logs of the data flow.

Would these actions be relevant?
* Reset compromised credentials.
* Conduct employee awareness training.
* Review email filters.

## Case 3: A Web Server Defacement Incident

The company's main website was defaced, with the homepage replaced with a political message by an unknown actor.

Would these artifacts be relevant?
* Web server logs.
* The defaced web pages.
* Intrusion detection system alerts.

Would these actions be relevant?
* Restore original web content from backups.
* Analyze the intrusion vector.
* Harden web server security configurations.

Case 4: A Malware Infection Incident

Network monitoring tools detected unusual activity, indicating that a Trojan signature was detected on the corporate network.

Would these artifacts be relevant?
* Malware samples.
* Registry keys.
* Network traffic logs.

Would these actions be relevant?
* Isolate affected systems.
* Conduct malware analysis.
* Delete the detected executable files.

## Consider the Real World Scenario

* What actions can FinanceFront Analytics take to quickly address the presented considerations once they arise?
* How can FinanceFront Analytics assess and prioritize the cybersecurity risks associated with sensitive data?

## Knowledge Check

Which of the following is a concern when a cybersecurity incident occurs?

A. The cost of new security software.

B. The scope of the incident and affected assets.

C. Which system first presented the alert notification.

D. The time of day the incident occurred.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

In the case of web server defacement, changing all user passwords is a relevant immediate action.

<details><summary>Answer</summary>
  <pre>
  False - In the case of web server defacement, the primary focus should be on identifying and fixing the security vulnerabilities that allowed the defacement rather than on changing user passwords.
  </pre>
</details>

## Summary

* During an incident, organizations must ask key questions regarding scope, data breaches, ongoing threats, infiltration methods, and legal implications.
* DFIR considerations include defining response teams, communication channels, evidence collection, business operation impacts, and the involvement of external entities.
* A data leak may require reviewing access and data export logs, securing exposed data, analyzing for unauthorized access, and notifying affected individuals.
* Social engineering attacks may include the examination of employee emails and network logs, resetting credentials, conducting awareness training, and reviewing email filters.
* Web server defacement can involve inspecting server logs and IDS alerts, restoring web content, analyzing intrusion vectors, and enhancing server security.
* A malware infection might prompt the examination of malware samples, registry keys, and network logs, as well as the isolation of systems, the execution of malware analysis, and the removal of executables.

# Mini-Investigation

## From Traditional to Digital Investigations

Digital and traditional forensics share several similarities. For example, both aim to uncover artifacts and evidence to reveal the truth regarding an event. This data should provide the what, when, how, and by whom in a way that prevents conflicting interpretations.

## Artifacts and Evidence

Artifacts refer to all physical or digital information systematically collected and examined to establish the facts in an investigation or legal proceeding. On the other hand, the term "evidence" specifically refers to artifacts or the information derived from them that directly impact the resolution of an investigation.

Note: These terms are often used interchangeably, although they are not the same.

## Examples of Evidence

In a court of law:
* Witness testimonies.
* Physical objects related to the crime: Weapons, clothing, etc.
* Documented records: Contracts, written communications, and official documents.
* Forensic evidence: DNA, fingerprints, and ballistic reports.

In digital forensics:
* Logs of user activity on a device.
* Recovered deleted files and emails.
* Timestamps that show the creation, modification, or access times of files.
* Internet browsing history, cookies, and cache files.

## Admissible vs Inadmissible Evidence

Not all evidence is automatically applicable in a court of law.

Admissible Evidence:
* Legally Obtained: Evidence gathered in compliance with legal standards and procedures.
* Relevant: Directly relates to the case, contributing to proving or disproving a fact.
* Reliable: Comes from a credible source and is collected and preserved without tampering.
* Properly Presented: Presented in court through a witness who can authenticate it.

Inadmissible Evidence:
* Illegally Obtained: Evidence gathered in violation of legal standards (e.g., without a warrant).
* Irrelevant: Does not relate to the case or has no bearing on the case's outcome.
* Unreliable: Comes from dubious sources or has been tampered with or altered.
* Improperly Presented: Evidence that is hearsay, speculative, or presented without proper authentication.

## Use Case: Applying DFIR to a Data Leak Investigation

A data leak occurred in your organization. During the briefing about the leak, one of the managers mentioned seeing a flash drive lying around in one of the conference rooms. Since the usage of flash drives is not common, it is immediately suspected of having been used to leak sensitive documents. The USB drive is soon found but appears to be empty.
* Can it still be used to prove files were leaked and identify the drives owner?

## Locard's Exchange Principle

Locard's exchange principle is a fundamental concept in forensic science. It states that whenever two objects (or data in the case of DFIR) come into contact, there is always a material transfer between them. This principle, formulated by Edmond Locard, establishes evidence in criminal cases by demonstrating that a perpetrator will always bring something into the crime scene and leave with something from it.

## Data Deletion from Digital Storage

When data is deleted from a digital device, it is often not immediately removed from the storage medium; instead, the space it occupies is marked as available for reuse. While this is done to optimize performance and revert unintended actions, specialized software can recover the ostensibly 'deleted' information and provide evidence of its existence until new data overwrites that space.

## PhotoRec

PhotoRec is an example of a powerful, open-source file-recovery software designed to recover lost files, including videos, documents, and archives from hard disks, CD-ROMs, and lost pictures from camera memory. PhotoRec reads the data directly from the storage rather than through the system's file explorer, allowing it to recover lost data without introducing further changes or overwriting deleted files, as a file explorer would typically do.
* Note: While there are some newer tools like Recuva, they often only allow limited functionality in their free version.

## Using PhotoRec

PhotoRec can be used with physical and digital copies of devices, often called "Disk Images." Since it reads the raw data, it considers a mounted disk image as if it were a physical disk. The downside is that you might need to specify the file system type and recovery options before starting the file recovery process.

![Using PhotoRec](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week1/Using%20PhotoRec.png)

## Proving the Leak

Data must be tied to the investigated event to be considered evidence. To prove that any of the recovered files are the ones leaked, digital fingerprints, such as hash values, should be used. Additionally, metadata within the recovered files can be checked and cross-referenced to establish a timeline and trace the source of the leak.

## Metadata in Files

Metadata is information often embedded within files that provides additional details about them. This data can include the date when the files were created and the software used to create them. Sometimes, this data is visible when looking at the file preferences, but in other cases, it might be embedded inside the file's raw data.

![Metadata in Files](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week1/Metedata%20in%20Files.png)

## EXIF

When files are produced by cameras, such as videos or images, there is another specific type of metadata called EXIF. EXIF, which stands for Exchangeable Image File Format, includes additional and more interesting data like the camera model, GPS location, and the exact time a photo was taken.

## Viewing EXIF Data

Since EXIF data is highly detailed, it is not visible when inspecting a file through the file explorer; however, it can be extracted using tools like ExifTool and can provide insights that have the potential to change the course of an investigation.

![Viewing EXIF Data](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week1/Viewing%20EXIF%20Data.png)

## Consider the Real World Scenario

* Why were the security measures at FinanceFront ineffective in detecting the leak?
* In this scenario, what is considered admissible evidence that could be used in a court of law?

## Knowledge Check

Is data immediately removed from the storage medium upon deletion?

A. Yes, it is instantly removed.

B. No, the space is marked as available for reuse.

C. Yes, but it can be recovered with simple tools.

D. No, it is encrypted instead.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

EXIF data includes GPS coordinates and camera models.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Digital and traditional forensics aim to uncover evidence that is admissible in a legal context.
* Evidence in investigations can be physical or digital, like log records and files.
* Tools like PhotoRec can recover lost data from various storage devices.
* Locard's exchange principle states that contact between two objects results in material transfer.
* Deleted data remains on the storage medium until overwritten, potentially allowing recovery.
* Proving a data leak involves comparing the metadata and hash values of recovered files with leaked data.
* EXIF metadata in images contains details like GPS coordinates and camera models, which are useful in investigations.

# Significant Entities and Frameworks

## Contributors to DFIR

A significant advancement in DFIR practices over the years can be attributed to two organizations:
* The National Institute of Standards and Technology (NIST)
* SysAdmin, Audit, Network and Security (SANS) Institute

Both organizations continuously contribute to research and development in the field, promoting the advancement of techniques, tools, and best practices.

## NIST

NIST mainly provides authoritative guidelines and frameworks for DFIR practices, such as the NIST Special Publication 800-86, "Guide to Integrating Forensic Techniques into Incident Response." This guide offers structured approaches and best practices for conducting digital forensics investigations and managing incident responses effectively.

## SANS

SANS also established well-known frameworks, such as the six stages of IR, detailed in their publication "Incident Management 101 Preparation and Initial Response"; however, it primarily focuses on training courses. SANS regularly conducts conferences, webcasts, and other events that provide platforms for DFIR practitioners to learn, share knowledge, and connect.

## The Importance of Frameworks in DFIR

Frameworks in digital forensics and incident response help ensure legal compliance by outlining standardized procedures for evidence collection, analysis, and reporting. This standardization ensures the admissibility of digital evidence in legal proceedings and upholds the principles of legality and due process, which are essential in forensic investigations.

## Consider the Real World Scenario

* In what ways can regular reviews and updates of the incident response plan, as per the frameworks, help Finance Front Analytics minimize the impact of future cybersecurity incidents?
* How can FinanceFront incorporate lessons learned from past incidents into their ongoing DFIR strategies to continuously improve their cybersecurity posture?

## Knowledge Check

What is the primary purpose of following a structured framework in digital forensics like the NIST Special Publication 800-86?

A. To guarantee a successful legal outcome.

B. To streamline the digital investigation process.

C. To create a legally defensible process.

D. To minimize the time spent on training.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

The SANS framework is less detailed than the NIST framework and only provides a high-level incident response overview.

<details><summary>Answer</summary>
  <pre>
  False - The SANS framework is quite detailed and comprehensive, offering sp,ecific guidelines and best practices for incident response, not just a high-level overview.
  </pre>
</details>

## Summary

* NIST and SANS significantly contribute to the advancement of DFIR through research, frameworks, and training.
* Following frameworks like NIST and SANS ensures legal compliance, standardizes evidence handling, and maintains admissibility in legal proceedings.
* Frameworks assist in upholding legality and due process in forensic investigations.