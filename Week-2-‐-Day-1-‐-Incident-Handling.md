# Containment Stage

The objective of incident containment is to limit the impact of a security breach by isolating affected systems and preventing the further spread of the incident. During containment, it is crucial to understand the incident in its entirety, specifically whether the organization is already compromised or whether the incident is still in progress.

## Containment Considerations

* What are the immediate steps to isolate the affected systems without disrupting critical business functions?
* How can we maintain the integrity of logs and evidence throughout the containment process?
* Which communication channels should remain open to ensure team coordination during containment?
* How do we ensure containment efforts do not inadvertently destroy valuable forensic data?
* What protocols are established for escalating containment measures if the initial response is insufficient?

If the planning stage is carried out properly, most of these questions will already be answered.

## The Rush to Act

An organization may face an "act or wait" consideration, a strategic decision about whether to intervene immediately to remediate an incident or to wait and observe the threat actor's actions to gather more intelligence. This decision will inevitably affect the organization's ability to understand the adversary's tactics and intentions, but also bears the risk of allowing further damage or loss of sensitive data.

## Reasons to Wait

Most often, waiting should be viewed as a positive decision for several reasons:
* Gathering Threat Information: Waiting can provide an opportunity to learn more about the attacker's methods, goals, and extent of infiltration, which can inform a more strategic response.
* Obtaining IoCs: By monitoring the attacker's activities, an organization can collect additional indicators of compromise (IoCs), aiding in strengthening future defenses.
* Strategic Planning: Delaying action allows for more time to develop a comprehensive containment and eradication strategy that could prevent tipping off the attackers, potentially leading to a more effective resolution.

## Legitimate Immediate Actions

Aside from moving to remediation, immediate steps can be taken to control the impact of the incident, focusing on isolation, evidence preservation, and communication.
* Isolating Affected Systems: Disconnect or segment affected systems to prevent the spread of the incident.
* Maintaining Evidence Integrity: Implement forensic best practices to document evidence and ensure it is not altered or destroyed.
* Proper Team Communication: Establish and maintain clear, concise, and secure communication within the response team.

## Threat Information and Indicators of Compromise

Threat information includes any data that can be processed and analyzed to understand how an attacker operates, the infrastructure they use, and the techniques they employ. Indicators of compromise (IoCs) are part of the threat information that refers specifically to forensic data, such as log entries or files, that can identify potentially malicious activity on a system or network by the relevant threat.

## IoC Use in IR

In incident response, IoCs have several uses:
* They can serve as warning signs that a security breach has occurred or is currently underway.
* They can aid in identifying specific cyberthreats and threat actors.
* They can be searched for in systems and networks, enabling rapid detection in case of an incident.

## Information from Other Breaches

Adversaries attempt to operate swiftly and efficiently; as such, they will likely use the same techniques and tools against different targets instead of attempting new techniques every time. This assumption allows CSIRTs to benefit and reuse information gathered during other incidents at different organizations if IoCs are shared.

## Consider the Real World Scenario

* Given the uncertainty surrounding the nature of the threat, how can the team effectively gather intelligence to understand the source of the attack?
* Considering the "act or wait" dilemma, should the team act immediately to remediate the incident or observe the threat actor's actions?

## Knowledge Check

What is an indicator of compromise (IoC)?

A. A tool used to upgrade security systems.

B. A cybersecurity training module.

C. A piece of forensic data identifying potentially malicious activity.

D. A type of malware.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

What is the purpose of IoCs in incident response?

A. To indicate a potentially malicious activity.

B. To train employees on cybersecurity.

C. To install new security updates.

D. To improve the classification of the attack.

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

During containment, understanding whether the incident is still in progress or the organization is already compromised is not necessary.

<details><summary>Answer</summary>
  <pre>
  False - It is crucial to understand whether the incident is still in progress or if the organization is already compromised.
  </pre>
</details>

## Summary

* Incident containment aims to limit the impact of a security breach by isolating affected systems and understanding the full scope of the incident.
* Immediate containment steps include isolating affected systems without disrupting business, maintaining the integrity of evidence, ensuring team communication, and preserving forensic data.
* The "act or wait" decision in incident response involves weighing immediate intervention against observing the threat actor to gather intelligence.
* Waiting can be beneficial for gathering threat information, obtaining indicators of compromise (IoCs), and strategic planning.
* IoCs are forensic data that indicate potential malicious activities and are crucial for early detection and response to cybersecurity incidents.

# Basic Malware Analysis

## Malware - Recap

Malware, short for "malicious software," is designed to cause damage or enable unauthorized actions on a computer system or network. Malware is divided into various families with distinct characteristics and behaviors, such as viruses, ransomware, and spyware, reflecting the attacker's diverse tactics and objectives. In some cases, responding to an incident will require the CSIRT to deal with malware.

## Common Malware Types - Recap

* Ransomware
* Rootkit
* Backdoor
* Trojan
* Scareware
* Virus
* Worm
* Keylogger

## AV Engines in IR

Antivirus (AV) engines can be used during incident response to quickly scan and identify known malware signatures and understand the scope of an infection. AV engines can also assist in threat triage and efficiently containing and remediating an attack if the signatures and rules are updated appropriately.

## Undetected Threats

In the less fortunate case of the AV failing to identify the threat, the alternative would be to look at other sources, such as Virus Total. VirusTotal aggregates multiple antivirus engines and website scanners to provide a comprehensive overview of the security threats associated with identified files or links.

## Consider What You Upload

While VirusTotal has many benefits, it does not store and share information about uploaded files and might reveal sensitive information. Instead of uploading files, it is often recommended to only conduct hash, name, or URL lookups at the initial stages of the investigation.

![Consider What You Upload](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week2/Consider%20What%20You%20Upload.png)

## Malware Investigation Techniques

When facing "new" malware or malware that has not yet been picked up by AVs, there are still a few actions that can be taken:
* Malware Analysis: Describes all actions, methods, and tools used to identify and study malicious behavior.
* Reverse Engineering: The process of deconstructing an executable to reveal its design, architecture, and activity.

These techniques are associated with one another but can also be applied independently.

## Analysis Methods

* Basic Static Analysis: Analyzing malware without executing it to identify indicators of its intent.
* Basic Dynamic Analysis: Monitoring a real-time malware operation to understand its behavior.
* Advanced Static Analysis: Thorough examination of code using techniques to uncover operations.
* Advanced Dynamic Analysis: Examining the execution of the malware with debugging and runtime analysis tools.

## Static Analysis

Static analysis provides a lot of useful information, even without executing the malware. It can be particularly useful when information is needed at the early stages of an incident. Static analysis can help identify if a suspected executable is performing suspicious actions or if it's likely a false positive. If it is found to be malicious, static analysis can be used to identify IoCs and pass them to the Soc for further monitoring.

## Viewing Raw Data

A common and simple technique used in static analysis is to inspect and search through the raw data of an executable for specific byte patterns. This can be done using hex viewers, which view the raw data of any file and, in the case of executables, can be used to identify signatures and function calls.

![Viewing Raw Data](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week2/Viewing%20Raw%20Data.png)

## Magic Bytes

When viewing raw data, a good starting point is to look at its "magic bytes," which are often tampered with when malware attempts to evade detection. Magic bytes, also referred to as magic numbers, are specific sequences of bytes at the beginning of a file that uniquely identify the file type and format. While a file extension can be altered to deceive the user viewing it, magic bytes remain immutable; any alteration would render the file unreadable by the computer.

![Magic Bytes](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week2/Magic%20Bytes.png)

## Binwalk

While hex viewers provide a way to view the data of an entire file, Binwalk is a more focused tool that enables the identification of magic byte patterns. Binwalk can be used to quickly identify files hidden within other files, as malware often is, or it can be used to detect the true file types that have been altered to avoid appearing as executables to an unsuspecting user.

## Binwalk Output

The following image shows the output of Binwalk for a .docx file that contains additional embedded files.

![Binwalk Output](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week2/Binwalk%20Output.png)

## Sysinternals Suite

Sysinternals is a collection of tools that help manage, diagnose, troubleshoot, and monitor the Windows environment. This functionality can also be used to inspect system processes, file activities, and network traffic, helping trace the origins and movements of malicious actors within a compromised system. Sysinternals tools are also available in a 'portable' version that can be used during IR without installation.

## Strings

The strings utility is an example of a tool that prints all the hard-coded strings in an executable file. In this case, a string is considered any combination of three or more ASCII characters. Locating hard-coded strings can be used to understand the executable's functionality or identify non-code information such as URLs. Strings binary is also available for Linux and performs the same operation.

![Strings](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week2/Strings.png)

## Sigcheck

Sigcheck is another utility from the Sysinternals Suite that is used to verify file version numbers, digital signatures, and timestamp information for any file on a Windows system. Sigcheck can help identify unsigned or potentially malicious files.

![Sigcheck](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week2/Sigcheck.png)

## Further Investigation

During the initial stages of incident response, basic static analysis is often sufficient to identify indicators of compromise and assess the scope of a security breach, enabling a swift preliminary assessment. If the analysis suggests a more complex or sophisticated threat, an in-depth analysis can be delegated to cybersecurity experts specializing in advanced techniques, such as dynamic analysis or reverse engineering.

## Consider the Real World Scenario

* In what ways can FinanceFront use tools like VirusTotal, Binwalk, and Sysinternals Suite to gather more intelligence about the source of the attack and the nature of suspected malware?
* How can FinanceFront ensure that the analysis process is thorough yet efficient to mitigate the threat quickly?

## Knowledge Check

What does basic static analysis involve?

A. Executing the malware.

B. Monitoring malware in real time.

C. Analyzing the malware without executing it.

D. Debugging the malware.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

What are 'magic bytes'? 

A. Random bytes that cause system errors.

B. Specific byte sequences that identify file format and type.

C. Bytes that encrypt data in a file.

D. Part of a digital signature.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Sigcheck is used to verify network configurations in a Windows system.

<details><summary>Answer</summary>
  <pre>
  False - Sigcheck verifies file version numbers, digital signatures, and timestamps.
  </pre>
</details>

## Summary

* Malware is software designed to cause damage or enable unauthorized actions on computer systems.
* Common malware types include rootkit, backdoor, Trojan, scareware, dropper, worm, and keylogger. AV engines are crucial for scanning and identifying known malware signatures in incident response.
* Virus Total is useful when AV engines fail to identify malware as it aggregates multiple antivirus engines and website scanners.
* Malware analysis and reverse engineering are key techniques for investigating new or unrecognized malware.
* Analysis methods include basic and advanced static analysis and basic and advanced dynamic analysis.
* Static analysis provides vital, early-stage information without executing the malware, helping identify IoCs.
* Tools like hex viewers and Binwalk can visualize and analyze file data, including identifying magic bytes and hidden files.
* The Sysinternals Suite offers a range of tools for managing and diagnosing Windows systems, useful for tracing malicious activities.
* Strings and Sigcheck, both Sysinternals tools, serve distinct purposes: Strings analyzes hard-coded strings within files and Sigcheck verifies file information.
* Basic static analysis is often sufficient in the initial stages of incident response to identify IoCs and assess the scope of a breach.

# Eradication and Recovery Stages

## Eradication

Proper eradication in incident response is essential to ensure that all aspects of the threat are completely removed from the system, which is key to preventing the incident from resurfacing. Without thorough eradication, remnants of the threat can remain dormant and reactivate, leading to a recurrence of the security breach.

## Exemplary Actions

During the eradication phase, actions such as systematically removing detected malware, applying security patches to exploited vulnerabilities, and changing compromised passwords and credentials are undertaken. Hardening security measures and updating firewall rules to block malicious traffic are also critical to prevent the re-entry or persistence of threats.

## Follow-Up Monitoring

It is important to closely monitor IoCs after an incident to ensure that all traces of the threat were eliminated and to detect any signs of a potential resurgence. No rules dictate that only one threat actor may attack in a given timeframe and there is no limitation to the number of attempts a threat actor can make if they fail the first time around.

## Risks During Eradication

Eradication can be very tricky and can even pose additional risks beyond the scope of the incident, including:
* Collateral Damage: Eradication efforts can inadvertently disrupt business operations or affect system stability, leading to unintended downtime or performance issues.
* Reinfection Risk: If the eradication is not thorough, malware or attackers can re-establish their presence, leading to a cycle of reinfection and additional containment and eradication efforts.
* Data Loss: Valuable data can go missing during eradication, especially if removing deeply embedded threats requires significant system alterations or disk formatting.
* Evidence Loss: Valuable forensic evidence can be lost during the eradication process if not handled and documented properly, which can be crucial for understanding the breach.

## Recovery

The recovery process typically occurs once the incident has been contained and eradicated. This stage involves:
* Restoring systems and data from backups.
* Patching vulnerabilities.
* Verifying system integrity and security.

## Recovery Time

The duration of the recovery process can vary widely, typically ranging from hours to weeks, depending on the extent of the damage and the effectiveness of the recovery plan. Factors such as the size of the organization, the complexity of the affected systems, and the preparedness of the incident response team significantly influence the recovery time.

## Disaster Recovery Plan

A disaster recovery plan (DRP) is a documented and structured approach with instructions for responding to unplanned incidents such as natural disasters, cyberattacks, or any other disruptive events. It includes strategies to minimize the effects of a disaster so an organization can continue to operate or quickly resume mission-critical functions.

## Recovery Process

If the organization is adequately prepared, it should have a DRP ready to activate.
1. Activation: Initiate the predefined recovery plan upon confirmation that the incident is contained.
2. Restoration: Execute the recovery procedures outlined in the plan, including restoring data from backups and repairing affected systems.
3. Verification: Test systems to ensure they are functioning as expected and confirm the security of the restored systems.
4. Documentation: Record the recovery process, noting any deviations from the plan, and take note of key learnings for future reference.

## Recovery Scope

* Data Restoration: Recovering data, files, or records from backups and ensuring their integrity.
* System Repair/Rebuild: Rebuilding affected systems and applications from clean states in case those were compromised.
* Security Updates: Applying patches and updates to address vulnerabilities and prevent recurrence of the incident.
* Testing: Conducting thorough tests to ensure systems are functioning as intended and that the incident is fully resolved.

## Consider the Real World Scenario

* After the immediate threat is contained and eradicated, what long-term monitoring strategies should FinanceFront implement to ensure no incident recurrence?
* What measures can FinanceFront take to ensure that the recovery process is comprehensive and leaves no vulnerabilities unaddressed?

## Knowledge Check

Which action is NOT part of the eradication phase?

A. Removing malware.

B. Applying security patches.

C. Changing compromised passwords.

D. Conducting employee training sessions.

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

Which of the following is a critical step in the incident recovery process?

A. Hiring new security staff.

B. Restoring data from backups.

C. Expanding the implemented security controls.

D. Reviewing operational costs.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Following an incident, recovery time solely depends on the size of the organization.

<details><summary>Answer</summary>
  <pre>
  False - Recovery time depends on various factors, including the extent of the damage, the complexity of affected systems, and the preparedness of the incident response team.
  </pre>
</details>

## Summary

* Eradication is crucial in incident response for completely removing threats to prevent recurrence.
* During the eradication phase, key actions include removing malware, applying patches, changing compromised credentials, and updating security measures.
* Monitoring IoCs after an incident is essential to ensure that all traces of the threat are eliminated and to detect signs of potential resurgence.
* Risks during eradication include collateral damage, reinfection, and data and forensic evidence loss.
* The recovery process involves restoring systems and data, patching vulnerabilities, and verifying system integrity and security after containment and eradication.
* Factors that influence recovery time include the organization's size, the complexity of affected systems, and the preparedness of the incident response team.
* A DRP is a structured approach used to respond to unplanned incidents.
* The recovery scope encompasses data restoration, system repair and rebuild, applying security updates, and conducting thorough system tests to ensure full incident resolution.