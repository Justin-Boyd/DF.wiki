# Incident Response Fundamentals

The primary goal of incident response (IR) is to manage and mitigate a security incident or cybersecurity event to minimize damage, recovery time, and costs.

## The Cost of Unhandled Incidents

Unhandled incidents can lead to severe data loss or theft and significant reputational and financial damage. Additionally, incidents may result in legal penalties and erosion of customer trust. Even a basic incident response plan can reduce chaos and mitigate damage more effectively than having no plan at all.

![The Cost of Unhandled Incidents](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week1/The%20Cost%20of%20Unhandled%20Incidents.png)

## Incident Terminology

Event:
* Any observable occurrence in a network or system that may or may not lead to an incident.
* Events include regular operations as well as anomalies.

Incident:
* An occurrence that threatens the confidentiality, integrity, or availability of an information system or the information it handles.

Breach:
* A specific type of incident where information is confirmed to be disclosed to an unauthorized party.

## Incident Response Start

The incident response process starts before an incident occurs. It involves thorough planning, establishing procedures, defining roles, and deciding on communication strategies. This proactive mindset ensures that an organization can respond swiftly and effectively, mitigating the impact of any incident.

## Responsibility for Incident Handling

Many people are involved when an incident occurs. Still, an organization should have a defined computer security incident response team (CSIRT) that is responsible for managing the incident and that possesses the proper training and tools to do so.

## CSIRT

The CSIRT team can include IT professionals, security experts, and key decision-makers working with other departments and external stakeholders, such as law enforcement, to resolve the incident efficiently. Although CSIRTs and security operations centers (SOCs) are sometimes mentioned together, they don't necessarily share the same personnel or operate as a unified unit.

## CSIRT vs SOC

The SOC serves as the eyes and ears, constantly surveilling for security anomalies. At the same time, the CSIRT acts when an incident is identified, taking charge of the incident management and response process.

## Additional Roles

Incident handling requirements are not purely technical; during an incident, non-technical roles such as public relations are also crucial in managing communication with stakeholders and maintaining the organization's reputation. Some of the people involved are:
* The CEO
* Public relations
* Board of directors
* IT/Sysadmins
* Network team
* Network operations center (NOC)
* Help desk
* Outsourced contractors

## Differences in Incident Handling

Incident response may vary significantly across organizations as it should be tailored to their specific operational structures, regulatory requirements, and risk profiles. For example:
* A financial institution might prioritize securing transaction data and regulatory reporting.
* A healthcare provider would focus on protecting patient information and ensuring the continuity of medical services.

## Incident Playbooks

Organizations should strive to have incident playbooks that provide detailed, step-by-step instructions for responding to specific security incidents, ensuring consistent and efficient action. They should outline responsibilities, processes, and communication flows tailored to scenarios such as phishing attacks, ransomware infections, or data breaches.

## Consider the Real World Scenario

* Given the specific threat that CipherClaw poses to financial institutions, which scenarios should FinanceFront Analytics consider for its incident playbooks and how should these be tailored to its critical assets?
* What criteria could FinanceFront Analytics use to prioritize incident response in case of simultaneous incidents and how can these criteria be effectively communicated and understood by the entire IR team?

## Knowledge Check

What is the primary goal of incident response?

A. Minimizing downtime.

B. Minimizing damage and recovery time.

C. Increasing asset protection.

D. Reducing workforce.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

What is the difference between a CSIRT and a SOC?

A. A CSIRT manages finances, while a SOC handles security.

B. CSIRT and SOC are always the same team.

C. A CSIRT responds to incidents, while a SOC monitors security anomalies.

D. A SOC is a customer service department.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Incident response only begins after an incident has occurred.

<details><summary>Answer</summary>
  <pre>
  False - The incident response process starts with planning before an incident occurs.
  </pre>
</details>

## Summary

* The primary goal of incident response is to manage and mitigate security incidents to minimize damage, recovery time, and costs.
* Unhandled incidents can lead to severe data loss, reputational damage, and legal penalties.
* The incident response process involves planning, establishing procedures, defining roles, and deciding on communication strategies before an incident occurs.
* A computer security incident response team (CSIRT) typically includes IT professionals, security experts, and key decision-makers.
* The SOC monitors for security anomalies while the CSIRT responds to incidents.
* Non-technical roles, such as public relations, are also a part of incident management.
* Incident playbooks provide detailed instructions for responding to specific security incidents.
* Incident response strategies and playbooks differ across organizations and are tailored to their specific needs.

# The Six Stages of IR

## SANS Incident Response Framework

While incident response approaches usually differ between organizations, the SANS (SysAdmin, Audit, Network, and Security) Institute provides a general framework outlining six stages for any incident response. These stages are often used as a guideline for developing a more comprehensive incident response plan. The stages are:
1. Preparation
2. Identification
3. Containment
4. Eradication
5. Recovery
6. Lessons Learned

## Stage 1: Preparation

The preparation stage involves:
* Creating an incident response policy.
* Developing incident response plans.
* Setting up communication protocols.
* Training the incident response team to be ready for a security incident.

This prolonged process includes assessing risks and conducting incident simulations with the team to ensure readiness.

## Stage 2: Identification

This stage encompasses incident detection and the immediate actions that follow, including determining the scope of the incident using tools and processes to understand the nature of the attack and the systems affected. This stage is often initiated by any of the implemented security measures, indicating that the team should start executing the response plan and reacting to the situation.

## Stage 3: Containment

Once an incident is identified, short-term containment is executed to stop the immediate damage; this should be followed by a long-term containment strategy to prevent further spread or damage. Isolating affected network segments to prevent the spread of malware is a standard containment action, followed by applying security patches to close exploited vulnerabilities.

## Stage 4: Eradication

This phase of incident handling involves eliminating the root cause of the incident, such as removing malware from infected systems. Actions conducted in this phase should be executed carefully and thoroughly, as partial remediation may result in the system becoming reinfected.

## Stage 5: Recovery

During recovery, affected systems and services are restored and brought back into the operational environment, ensuring that they are clean and secure.

## Stage 6: Lessons Learned

After an incident, the team should review and document what happened, what was done to intervene, and how the incident was resolved, leading to improvements in the incident response plan and processes.

## Example: Ransomware Incident

Applying the six stages of IR to a ransomware incident could resemble the following:
1. Preparation: Create monitored lists of ransomware file extensions and back up the organization's data.
2. Identification: Monitor for blocked extensions and identify a potentially encrypted file.
3. Containment: Isolate infected workstations by disconnecting them from the network.
4. Eradication: Image the system's hard drive and fix vulnerabilities.
5. Recovery: Restore from backup and search online for decryption tools to decrypt unrecovered files.
6. Lessons Learned: Create a report about the incident and update protocols.

Note: This is not an IR plan but rather an example of how the previously mentioned steps can be applied in the context of a ransomware incident.

## Resemblance to Other Methodologies

Other similar frameworks reinforce this process of managing and responding to incidents. For example, the NIST IR framework condenses its approach into four key phases:
1. Preparation
2. Detection and analysis
3. Containment, eradication, and recovery
4. Post-incident activity

While the SANS incident response framework performs a more detailed segmentation of the incident response process, both frameworks define the same flow of events.

## IR Pitfalls

A common IR pitfall is that organizations often overlook the crucial 'lessons learned' phase, failing to improve their defenses and prepare more effectively for future incidents. Additionally, and perhaps a more severe issue, is the premature rush to eradicate a threat before correctly identifying and containing it. Skipping proper scoping can lead to the incomplete removal and potential re-emergence of the threat.

## Consider the Real World Scenario

* What strategies can be implemented to ensure that the FinanceFront Analytics team not only memorizes the SANS incident response steps but also applies them effectively under real world pressure?
* What considerations might cause FinanceFront Analytics to follow the NIST framework over the one described by SANS?

## Knowledge Check

What is the first stage in the SANS incident response framework?

A. Identification

B. Containment

C. Preparation

D. Recovery

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

In the context of a ransomware incident, what is an example of a recovery action?

A. Monitoring for blocked extensions.

B. Restoring from backup.

C. Isolating infected workstations.

D. Creating denylists.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

A common pitfall in incident response is rushing to the eradication phase.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* The SANS incident response framework outlines six stages: Preparation, identification, containment, eradication, recovery, and lessons learned.
* The preparation stage involves creating policies, plans, communication protocols, and team training.
* Identification includes detecting incidents and determining their scope.
* Containment focuses on stopping immediate damage and preventing further spread. 
* Eradication involves eliminating the root cause of the incident.
* Recovery is about restoring and securing affected systems.
* Lessons learned encompasses reviewing and documenting the incident for future improvements.
* The NIST framework condenses its IR approach into four key phases.
* Common IR pitfalls include neglecting the 'lessons learned' phase and prematurely rushing to eradicate a threat without proper identification and containment.

# Preparation Stage

During preparation, the following aspects should be identified and clearly defined:
* Organizational assets
* Implemented security measures
* Team responsibilities
* Tools and technology
* Communication strategy
* Partnerships
* Legal and regulatory compliance

## Organizational Assets

Assets within an organization are objects of value that are directly related to the achievement of organizational goals. These can range from tangible assets like computers, servers, and network infrastructure to intangible assets such as data, intellectual property, and software applications.

## Characteristics of an Asset

Assets have characteristics, such as:
* Their fiscal value.
* Their criticality to the organization.
* The ways in which they are integrated into business objectives.

These attributes can contribute to determining their importance within the organization's overall security strategy. Understanding these characteristics is crucial for prioritizing assets in incident response planning and efforts.

## Asset Protection Example

Consider a customer database as an asset; the database is critical for the company's operations and contains sensitive personal information. During a data breach incident, protection steps might include:
* Executing procedures to isolate the database to prevent further unauthorized access.
* Implementing strengthened access controls.
* Enabling extended logging for other unusual activities.

## Responsibility Allocation

The RACI matrix, which stands for Responsible, Accountable, Consulted, and Informed, is typically used in project management to clarify roles and responsibilities in a process or project. In incident response, it can be utilized to assign specific roles and responsibilities for each incident alert, ensuring clear communication and accountability for actions taken during an incident.

## RACI Matrix Example

| Incident | Incident Analysis | Incident Manager | Support Level 2/3 | IT Staff |
| :--- | :--- | :--- | :--- | :--- |
| Identification Stage | R | R | R | R |
| Incident Categorization | - | - | - | I |
| Service Request | - | - | - | I |
| Prioritization | C | R, C | - | C, I |
| Major Incident | - | A, R, C, I | - | I |
| Functional Escalation | C | - | C, I | I |

## Preparing Tools and Technology

Having tools that are tailored to the technologies used by an organization ready in advance is crucial for reducing downtime and the potential for extensive damage to the organization's systems and data. If the IR team lacks preconfigured tools for the organization's technologies, they may face significant delays and challenges in effectively capturing evidence. This can also lead to poor incident management, potentially leading to increased damage in prolonged recovery times.

## Improving Readiness

To enhance their incident preparedness, the CSIRT should maintain a 'jump kit' containing essential tools, such as read-only switches and flash drives for media acquisition. The team should also set up specialized virtual machines to investigate malware and operate with snapshots from the initial system setup.

## Jump Kit Content Example

For instance, law enforcement personnel who specialize in computer crime will likely use a jump kit containing the following:
* Powerful laptop.
* Screwdriver, flashlight, tweezers, etc.
* USB drive with essential applications (read-only).
* Packet sniffers and network monitoring tools.
* Blank media disk drive.
* Network cables.
* Write-blocking device(s) and hard drives.

## Modern Infrastructure Considerations

When responding to incidents in cloud environments, a different approach is required compared to traditional on-premises environments. Since cloud services are dynamic, IR preparation might focus on tools and strategies that provide data visibility and control. This consideration requires adapting cloud-centric measures, logging and monitoring policies, and working with DevOps and IT on the incident plans.

## Internal Communication Channels

During an incident, specific communication channels may become unavailable or compromised, underscoring the importance of having predefined and secure alternatives for coordination and information sharing. Defining multiple redundant channels ensures that the incident response team maintains critical communication, makes informed decisions, and coordinates effectively under adverse conditions.

## The Importance of External Communication

As stakeholders and the public demand timely and accurate information, there's significant pressure to manage external communications effectively during high-profile incidents. It's imperative to carefully balance transparency with discretion to maintain trust while safeguarding sensitive details about the incident response efforts.

## Working with External Entities

Organizations often find it challenging to contain all necessary cybersecurity expertise in-house, leading them to rely on specialized cybersecurity firms for additional support. These firms provide a depth of knowledge and resources to effectively respond to and mitigate complex security incidents. If such dependence exists, the internal IR team should clearly understand who to contact in case of an incident.

## Consider the Real World Scenario

* What criteria should FinanceFront consider to determine the level of protection for its assets?
* Which external cybersecurity services might FinanceFront want to integrate into its incident response strategy?

## Knowledge Check

What is the purpose of a RACI matrix in incident response?

A. To prioritize assets based on their value.

B. To identify the most critical threats.

C. To clarify incident management roles and responsibilities.

D. To catalog all organizational assets.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Which of the following is a critical characteristic to consider when assessing the importance of an asset in an organization?

A. The location of the asset.

B. The fiscal value and criticality to the organization.

C. The cost of the asset.

D. The age of the asset.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Having a well-defined communication strategy for both internal and external stakeholders is crucial during a security incident.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Incident response preparation includes defining organizational assets, security measures, team roles, tools, communication strategies, partnerships, and compliance aspects.
* Organizational assets are both tangible and intangible and can be defined based on their fiscal value, criticality, and business integration.
* Asset protection in breaches involves steps like isolation, access control strengthening, and extensive logging. 
* The RACI matrix is a tool used to clarify roles and responsibilities in incident response, ensuring effective communication and accountability.
* Having organization-specific tools and technologies at the ready is essential for quick and effective incident handling.
* A 'jump kit' with essential tools is vital for immediate incident response.
* Incident response in cloud environments requires strategies focused on data visibility and control.
* Effective external communication management is key in high-profile incidents, balancing transparency and discretion.
* Collaboration with specialized cybersecurity firms improves the handling of complex security incidents.

# Identification Stage

## Events are Always Occurring

Events continuously occur within an organization's digital infrastructure, although most are legitimate and benign activities essential for daily operations. Distinguishing between these ordinary events and potential security incidents is a challenge as it requires discerning the normal from the anomalous to ensure that security measures do not impede regular business functions.

## Incident Triggers

Several triggers can initiate the identification of an incident:
* Alerts from Security Tools: Anomalies detected by intrusion detection systems (IDS), antivirus software, or SIEM.
* Unusual System Behavior: Reports of unexpected system behavior, such as slow performance, system crashes, or unpredictable data flows, may indicate an incident and lead to an investigation.
* User Reports: Employees or customers reporting suspicious emails, files, or activities can often be the first indication of a security issue.
* External Notifications: Communication from external entities, such as law enforcement or other organizations, alerting to potential compromises detected from their end.

## Incident Identification

Once a potential incident is identified, IR actions should be quick and efficient. The team should focus on determining the nature and scope of the security event and escalating it appropriately.

Remember: Incidents might not be detected as the adversaries make their way into the organization, but rather as they exfiltrate its information.

## Enhanced Monitoring During Identification

Once an incident is identified, system monitoring should be tightened and the CSIRT and the SOC are expected to collaborate closely. The SOC's continuous monitoring and analysis provide the IR team with the identifiers to track the incident's trajectory and craft an informed and effective response strategy. The CSIRT's new findings are fed into the SOC threat feed to detect additional compromised systems.

## Handling Multiple Simultaneous Incidents

Organizations may encounter situations where they must simultaneously manage multiple incidents, stretching their resources and response capabilities. For instance, a company might be grappling with a data breach while also facing a ransomware attack, requiring the incident response team to triage, prioritize, and address each incident based on its severity and impact.

## Triage

Triage refers to the process of sorting and prioritizing incidents based on their severity, potential impact, and the resources required to address them. This approach lets response teams focus on the most critical issues first, ensuring an efficient and effective use of resources to mitigate threats.

## Triage Considerations

Things to note during triage:
* Severity Level: The seriousness of the incident in terms of the potential impact on the organization.
* Impact Scope: The extent to which systems, data, and operations are affected.
* Threat Type: The nature of the incident; whether it's malware, a phishing attack, DDoS, etc.
* Incident Source: Origin of the attack or security breach.
* Systems Affected: Specific servers, endpoints, and networks involved.
* Data Compromised: Identify sensitive or regulated data that may be at risk.
* Service Disruption: The degree to which business-critical services are interrupted.
* Response Urgency: The speed with which the incident must be addressed.

## Transitioning to Containment

As soon as an incident is identified, it is important to promptly collect logs and potential evidence to ensure a comprehensive understanding of its scope and impact. This data-gathering process can help trace the incident's origin, understand the attackers' methods, and aid in subsequent containment, recovery, and eradication strategies.

Note: From an IR perspective, collecting artifacts relevant to an investigation may be considered part of the triage.

## Data at Focus

While there will be a lot of data that can be relevant to an investigation, it's often good practice to focus on the following three artifacts during triage:
* Disk and memory images: Snapshots of the state of a computer's hard drive or volatile memory that could provide insights into the system's activities and potential security breaches.
* Network traffic captures: Recording data packets traveling across a network, which can be analyzed to detect malicious activities, unauthorized data exfiltration, and other activities.
* Application and system logs: Detailed records generated by operating systems and applications that can be crucial for tracing actions, understanding the timeline of activities, and identifying irregularities within the system.

## Triage Tools

When performing triage, many tools can help with the speedy acquisition of important artifacts:

Belkasoft Triage
* A tool designed for quick extraction and analysis of key digital evidence from a wide range of devices in a field environment.

F-Response
* A software suilte that enables real-time, read-only access to remote systems and physical devices for forensic examination and eDiscovery.

KAPE
* A versatile tool for fast acquisition and analysis of digital artifacts, streamlining data collection and processing in digital investigations.

## BelkaSoft Triage Options

BelkaSoft provides a simple and straightforward process that consists of:
1. Acquiring a memory image.
2. Configuring options for filesearch.
3. Searching through the drive and applications.
4. Exporting findings.

![BelkaSoft Triage Options](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week1/BelkaSoft%20Triage%20Options.png)

## Configuration and Search

The search option within BelkaSoft can be used to locate forensically relevant artifacts within the entire disk or a specific folder. In addition, the search can be refined with two options:
* Skin Identification (for sexual assault investigations): Enables the detection of images with substantial human skin tones, aiding in the efficient identification of potentially sensitive or illicit content.
* Hash Comparison: Comparing file hashes enables investigators to compare file hashes against known databases of hashes to quickly identify known or relevant materials.

![Configuration and Search](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week1/Configuration%20and%20Search.png)

## Consider the Real World Scenario

* What protocols and resources should FinanceFront Analytics have in place to ensure a quick and efficient response once a potential security incident is identified?
* How can FinanceFront Analytics stay informed about the latest tactics and techniques used by groups like CipherClaw?

## Knowledge Check

Which of the following is NOT typically considered a trigger for identifying a security incident?

A. Alerts from security tools, such as intrusion detection systems (IDS) and antivirus software.

B. News reports about new dangers of internet usage among employees.

C. Reports of unusual system behavior, such as slow performance or system crashes.

D. Communications about potential compromises from external entities like law enforcement.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Which type of data can be relevant during triage?

A. Disk and memory images.

B. Employee personal data.

C. Company financial statements.

D. Marketing strategies.

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

The main purpose of triage in incident response is to upgrade security software immediately after detecting a threat.

<details><summary>Answer</summary>
  <pre>
  False - The primary goal of triage in incident response is to sort and prioritize incidents based on their severity, potential impact, and the resources required to address them.
  </pre>
</details>

## Summary

* Incident identification often occurs through various triggers, such as alerts from security tools, unusual system behavior, user reports, and external notifications.
* Once a potential incident is identified, a rapid and efficient response is crucial to determine the nature and scope of the event.
* After identifying an incident, monitoring of systems should be tightened with close collaboration between the CSIRT and the SOC.
* The triage process involves sorting and prioritizing incidents by their severity, potential impact, and the resources needed for resolution.
* Important factors during triage include assessing the severity level, scope of impact, type of threat, source of the incident, affected systems, data compromised, service disruption, and response urgency.
* Once an incident is identified, it is crucial to quickly collect logs and potential evidence to fully understand its scope and impact.
* Tools such as Belkasoft Triage, F-Response, and KAPE are used for rapid acquisition and analysis of digital artifacts in incident response.