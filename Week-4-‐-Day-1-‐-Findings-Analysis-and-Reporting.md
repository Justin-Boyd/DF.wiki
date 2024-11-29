# Network Forensics

Network forensics is a significant domain within digital forensics that focuses on analyzing and investigating network traffic to detect and respond to cybersecurity incidents or anomalies that might be partially or completely invisible from the endpoint's perspective. Network forensics involves collecting and examining logs, network packets, and other data to identify unauthorized access, attacks, or policy violations within a network environment.

## Network Forensics vs Network Monitoring

Network forensics bears many similarities to network monitoring; they rely on the same tools and use similar approaches. However, there is a difference in the mindset:
* Network monitoring for security purposes is a continuous, proactive process that aims to detect and prevent security threats in real time before they can cause significant harm.
* Network forensics focuses on the detailed investigation and analysis of network traffic, primarily for post-incident analysis to understand the nature and impact of a security breach.

## Network Traffic Capture

The best source for a network investigation would be a packet capture, which effectively acts as a snapshot of network traffic during the incident, providing detailed information about the data being transmitted.
* The issue: Most small and medium businesses can't afford to continually record traffic.
* Optional solution: Start recording network traffic as soon as an incident is identified.

## Benefits and Challenges of Network Investigations

Network traffic, which constantly flows through various nodes and channels, presents a more challenging target for tampering than static data on an endpoint, where files and logs can be more easily altered or deleted. Multiple independent devices log the traffic and create a complex web of data points, making deliberate alteration or manipulation of all relevant evidence significantly more difficult.

## Log Data Sources

* Firewall Logs: Records of allowed and blocked network traffic based on firewall rules, useful for spotting unauthorized access attempts.
* Server Logs: Logs from servers that provide insights into the activities and transactions occurring on those servers.
* DNS Logs: Information about DNS queries and responses for investigating domain-related activities and potential malicious domain use.
* Web Application Logs: Records from specific applications that can show access patterns, user activities, and potential application-level attacks.

## Additional Data Sources

In larger organizations with more robust security measures, the following could also provide valuable insights:
* Intrusion Detection Systems (IDS): Actively monitor network traffic for suspicious activity and known threats and may provide correlation of logs relevant to the attack.
* Deep Packet Inspection: Perform a thorough examination of the data part of a network packet, which will enhance the relevant firewall logs.
* Proxy Servers: Act as intermediaries between users and the internet, which can log web traffic and provide an additional source of information for tracing and understanding network events.

## Proxy Servers

In network forensics, proxy servers are useful as they maintain web traffic logs, including source IP addresses, destinations, and timestamps, which can be vital for tracing activities. Additionally, since proxy servers often cache and sometimes decrypt and re-encrypt traffic, they are particularly helpful in identifying malicious requests and reconstructing user actions during an investigation.

## Investigation Focus

The network traffic investigation process is the same as other investigation processes. However, since network traffic introduces much more data than any filesystem, there are a few things to focus on:
* Analyzing network protocol irregularities: Looking for protocols not standard to the organization or endpoints involved.
* Anomalous traffic patterns: Unusual spikes or drops in network traffic or traffic at unexpected times might indicate malicious activity.
* Data exfiltration evidence: Large data transfers or connections to suspicious external IPs could suggest data theft.
* Analyzing timestamps: Constructing a flow of events based on timestamps and communication patterns.
* Correlating data from various sources: Combine data from switches, routers, servers, and applications to reveal the nature of the incident across the entire network.

## Network Forensic Tools

Network forensics relies on the same tools used for network monitoring:
* Wireshark can be used to inspect network packets, helping investigators decode protocols, understand network communication patterns, and identify anomalies.
* Zeek is used for its ability to generate detailed logs of network connections, file transfers, and other network events.
* Tcpdump is useful in network forensics due to its lightweight, non-intrusive packet-capturing capabilities, allowing investigators to record traffic on remote devices.

## Wireshark Statistics

While Wireshark is a Swiss Army knife of useful tools, its statistical capability is definitely one of the most useful ones.
* It can highlight protocol usage analysis.
* It can look at and filter traffic volume for particular devices.
* It can help the investigator focus on traffic from specific devices.

## Finding Files Transferred (Malware or Unauthorized Data Transfer)

Scenario: Identifying files transferred over the network during the incident time frame.

![Finding Files Transferred (Malware or Unauthorized Data Transfer)](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Finding%20Files%20Transferred%20(Malware%20or%20Unauthorized%20Data%20Transfer).png)

This extracts file transfer information, helping to identify any potentially malicious or unauthorized file movements.

## Inspecting SSL/TLS Traffic (Encrypted C&C or Exfiltration Attempts)

Scenario: Analyzing SSL/TLS traffic to identify any encrypted channels that could have been used for command and control or data exfiltration.

![Inspecting SSL/TLS Traffic (Encrypted C&C or Exfiltration Attempts)](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Inspecting%20SSL%20TLS%20Traffic%20(Encrypted%20C%26C%20or%20Exfiltration%20Attempts).png)

This command is useful for extracting server names and IP addresses associated with SSL/TLS connections, which can help identify suspicious encrypted traffic.

## Analyzing Connection Logs for Suspicious Activity

Scenario: Reviewing all connections made during the time of the incident to identify any suspicious activity.

![Analyzing Connection Logs for Suspicious Activity](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Analyzing%20Connection%20Logs%20for%20Suspicious%20Activity.png)

This command processes the pcap file with Zeek, focusing on connection logs, and uses zeek-cut to extract origin and destination IP addresses, destination ports, and services, then sorts and removes duplicates for easier analysis.

## Traffic Alerts That Could Be Missed

* Malware Signatures: Traffic patterns or payloads that match known malware signatures, indicating a malware infection.
* DNS Requests: Unusual or repeated DNS requests, especially to known malicious domains, which can be indicative of command and control communication.
* Known Payloads: Specific data packets that match the signatures of known malicious payloads as these can indicate specific types of attacks or malware that have been deployed within the network.

## TCPReplay

TCPReplay is a suite of open-source tools designed to edit and replay captured network traffic in pcap format. In network forensics, TCPReplay can be used to recreate network traffic scenarios based on historical data, allowing analysts to study the impact of specific traffic patterns or attacks, test network defenses, and train intrusion detection systems under controlled conditions.

## Replaying Traffic

Use TCPReplay to send the packets from your pcap file back onto the network. The basic command is:

![Replaying Traffic](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Replaying%20Traffic.png)

<interface> is the network interface (like eth0) and <file. pcap> is your pcap file. TCPReplay will then send the packets exactly as they were captured.

## Consider the Real World Scenario

* How can comprehensive network traffic recordings be balanced with the challenges of data storage and privacy concerns, especially in the context of sophisticated cyberattacks like that faced by FinanceFront Analytics?
* Given the overwhelming amount of data generated by network traffic, what strategies can be employed to effectively pinpoint critical evidence of a cyberattack without getting lost in the volume of less relevant data?

## Knowledge Check

What is a key difference between network forensics and network monitoring?

A. Network forensics is only used in small businesses.

B. Network monitoring is proactive, while network forensics is more investigative.

C. Network forensics does not involve log analysis.

D. Network monitoring doesn't use any tools.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

What does TCPReplay primarily do?

A. Protects networks from malware.

B. Parses email records.

C. Replays captured network traffic.

D. Creates virtual network environments.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Proxy servers do not play a significant role in network forensics.

<details><summary>Answer</summary>
  <pre>
  False - Proxy servers are essential in network forensics for maintaining detailed logs of web traffic, including source IP addresses, destinations, and timestamps.
  </pre>
</details>

## Summary

* Network forensics involves analyzing network traffic and logs to detect and respond to cybersecurity incidents.
* It is crucial for uncovering evidence that may be dispersed across various network components.
* While network monitoring is about proactive threat detection, network forensics focuses on detailed post-incident analysis.
* Continuous recording of network traffic is resource-intensive, often initiated only after an incident is identified.
* Network traffic analysis is challenging due to its complex flow through various nodes, but it provides a robust evidence base that is less prone to tampering.
* Key log data sources include firewall, server, DNS, and web application logs.
* Larger organizations also use IDSs, deep packet inspection, and proxy servers for more comprehensive insights.
* Proxy servers are useful in network forensics to maintain detailed web traffic logs.
* Network traffic investigations include analyzing protocol irregularities, unusual traffic patterns, evidence of data exfiltration, and timestamp correlation.
* Common network forensics tools like Tcpdump, Wireshark, and Zeek assist in traffic capture and detailed analysis.
* Identifying missed alerts in network forensics involves looking for malware signatures, unusual DNS requests, and known malicious payloads.
* TCPReplay is used to recreate and analyze network traffic scenarios using historical data.

# Log Analysis

Log analysis is the process of examining logs generated by computers, network devices, and applications to extract meaningful insights, diagnose problems, or understand system behavior. It involves parsing, aggregating, and analyzing log data to identify trends, detect anomalies, and respond to security incidents or operational issues.

## Importance of Logs

Logs are used in digital forensics to trace and reconstruct the sequence of events before, during, and after a cybersecurity incident, aiding in identifying the cause, extent, and perpetrators of the incident. Since logs are relevant to all systems, applications, and devices, log analysis plays a significant role in all forensic domains.

## Log Classification

Logs are often classified based on their source. For example:
* System logs
* Application logs
* Security logs
* Audit logs

Each type provides different insights relevant to forensic investigations.

## Logging Level

In addition to the log source, it is common to see logs classified by logging level:

![Logging Level](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Logging%20Level.png)

The lower the log level is, the more data is logged.

## Log Structure

Logs of different systems and applications may vary greatly. However, most logs have a common structure with four components:
* A timestamp indicating when the event occurred.
* A source identifier such as an IP address or device name.
* An event type or category.
* A detailed message or event description, which may include severity levels, user IDs, and error codes.

## Windows Event Viewer

![Windows Event Viewer](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Windows%20Event%20Viewer.png)

## Log Collectors

At scale, it makes no sense to keep logs separately as it increases the complexity of management and storage. Instead, forwarders will be configured to collect logs from several systems and combine them together in a more manageable manner.

## Correlating Logs

Correlating logs is essential to piece together events from different sources and times, providing a comprehensive understanding of a sequence of actions or incidents and identifying patterns or anomalies that are not apparent when viewing logs in isolation.

## Time Synchronization

The Network Time Protocol (NTP) helps ensure accurate and synchronized timestamps across various systems and logs that aid in correlating events and establishing a reliable timeline during forensic investigations. However, if systems are managed incorrectly, the investigator may need to keep this in mind in order not to overlook data.

## Logs on Linux

On Linux systems, logs are simple to find and read; in most distributions, logs will be found under /var/log and will be parsable using preinstalled Linux utilities.

![Logs on Linux](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Logs%20in%20Linux.png)

## Log Examples

Some of the common logs relevant to various investigations are:
* System Logs (/var/log/syslog): Contain a broad range of system messages, including system error messages, system startups, and kernel messages.
* Authentication Logs (/var/log/auth.log): Record user authentication activities, including logins, logouts, and authentication failures.
* Secure Shell (SSH) Logs (/var/log/secure or /var/log/sshd.log): Logs of SSH daemon, recording all attempts to connect to the systems remotely using SSH.
* DPKG Logs (/var/log/dpkg.log): For Debian-based systems, these logs track package installations and removals, providing insights into changes to system software.

## Application Logs

Depending on the services and applications installed on the investigated system, the following logs may be relevant as well:
* Apache Access and Error Logs (/var/log/apache2/access.log and /var/log/apache2/error.log): For servers running Apache, these logs record all requests made to the server and errors encountered by the server, respectively.
* Nginx Access and Error Logs (/var/log/nginx/access.log and /var/log/nginx/error.log): Similar to Apache, for servers running Nginx, these logs track requests and errors.
* SQL Logs (Location varies based on SQL server): For systems running SQL databases like MySQL (/var/log/mysql/) or PostgreSQL (/var/log/postgresql/), these logs record database transactions, queries, and administrative actions, crucial for investigating data access and manipulation issues, including SQL injection attacks.

## Searching through Logs

Aside from detecting anomalies, searching through logs is often meticulous work. This process usually involves chronological correlation, keyword searches, and specialized tools to parse and visualize log data, enabling investigators to reconstruct events and draw conclusions about the incident in question.

## Relevant Commands

There are many Linux text processing utilities that can help improve the search through logs:
* grep: A powerful tool for searching text using pattern matching, ideal for filtering logs by specific keywords, phrases, or regular expressions.
* awk: Useful for processing and analyzing text files, awk can filter logs based on specific fields or complex patterns.
* sed: A stream editor that can perform basic text transformations on an input stream (a file or input from a pipeline). It's useful for filtering and altering specific lines in log files.
* cut: Handy for extracting specific fields from each line of a file, making it useful for analyzing logs with a consistent format.
* sort: Useful for sorting log entries, for example, by timestamp, to make chronological analysis easier.
* uniq: Often used in conjunction with sort, uniq filters out or reports repeated lines in a file, which can be useful for identifying unique entries or repeated patterns in logs.

Normally, these utilities are not used all at once; instead, an investigator is most likely to start with grep and refine the search as new findings are discovered.

## Using Grep to Detect Failed SSH Logins

For example, when searching for failed login attempts, the following command can be used:

![Using Grep to Detect Failed SSH Logins](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Using%20Grep%20to%20Detect%20Failed%20SSH%20Logins.png)

If a brute-force attack was carried out against the system, the result would resample the following:

![Using Grep to Detect Failed SSH Logins](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Using%20Grep%20to%20Detect%20Failed%20SSH%20Logins%202.png)

## Expanding the Search: List All Attempted Usernames

Following this detection, the rest of the utilities can be applied to gain further insights:

![Expanding the Search: List All Attempted Usernames](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Expanding%20the%20Search%20List%20All%20Attempted%20Usernames.png)

This command filters lines with failed password attempts, extracts the ninth field (which is typically the username), sorts them, and lists each username once.

## Extract Attacker's IP Addresses

![Extract Attacker's IP Addresses](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Extract%20Attackers'%20IP%20Addresses.png)

This command uses awk to print the IP address (typically the fourth field from the end of the line), then sorts and lists unique IPs.

## Count Attempts per IP Address

![Count Attempts per IP Address](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Count%20Attempts%20per%20IP%20Address.png)

This is similar to the previous command, but it also counts and sorts the occurrences of each IP address.

## List Dates of Brute-Force Attempts

![List Dates of Brute-Force Attempts](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/List%20Dates%20of%20Brute-Force%20Attempts.png)

This extracts the date from each line and lists the unique dates.

## Consider the Real World Scenario

* How might the integration of log data from various systems enhance the understanding of a sophisticated cyberattack like the one faced by FinanceFront Analytics?
* Considering the APT identified, how can log analysis tools and techniques like grep, awk, and sed be effectively utilized to identify patterns of malicious traffic and unauthorized access?

## Knowledge Check

Which of the following is NOT a classification of logs?

A. System logs

B. Application logs

C. Surveillance logs

D. Security logs

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Where are system logs typically found in Linux distributions?

A. /var/log

B. /usr/bin

C. /var/www

D. /home/logs

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

System logs contain information about system startups, errors, and kernel messages.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Log analysis involves parsing and analyzing data to identify trends and anomalies, crucial in tracing cyber incidents in digital forensics.
* Logs are categorized based on sources like system, application, security, and levels like error, warning, debug, and information.
* Standard log structures typically include timestamps, source identifiers, event types, and detailed messages.
* Logs from various systems are collected for easier management, with correlation being key to understanding complex events.
* The Network Time Protocol (NTP) ensures accurate timestamps across systems, crucial for log correlation in forensic investigations.
* In Linux systems, logs are typically found under /var/log and are accessible with built-in utilities for reading and parsing.
* Tools such as grep, awk, sed, cut, sort, and uniq are used in log analysis, starting with grep and refining searches as needed.

# Windows Logs

## Logging On Windows

Windows operates with a distinct logging system known as Windows Event Viewer, which consolidates logs from various system components and applications into a centralized interface. Unlike logs in Linux, Event Viewer logs in Windows are saved in a specific binary format in .evtx files under C:\Windows\System32\winevt\Logs\.

## Windows Event Viewer

The Windows Event Viewer records a wide range of information, including system startup and shutdown times, hardware malfunctions, software errors, and security access information. This system categorizes logs and allows for easy monitoring, analysis, and troubleshooting of different aspects of the Windows operating system and installed applications.

## What to Look for in the Event Viewer

A forensic investigator examining the Windows Event Viewer would typically look for signs of unauthorized access, such as failed login attempts or unusual logon types, as well as evidence of system or application tampering, like unexpected shutdowns or changes in system settings. Additionally, the Event Viewer may contain indications of malware activity, such as repeated security alerts or error messages from antivirus software, to reconstruct the timeline and scope of a security incident.

![What to Look for in the Event Viewer](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/What%20to%20Look%20for%20in%20the%20Event%20Viewer.png)

## Event Viewer Log Filtering

To search through events, users need to filter logs based on criteria like event level (e.g., error, warning, information), event sources, event IDs, and date ranges to locate specific events or types of events within a potentially large volume of log data.

![Event Viewer Log Filtering](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Event%20Viewer%20Log%20Filtering.png)

## Useful Event IDs

| Event ID | Description |
| :--- | :--- |
| 4624 | An account was successfully logged on. |
| 4625 | An account failed to log on. |
| 4648 | A logon was attempted using explicit credentials. |
| 1102 | The audit log was cleared (indicative of an attempt to hide activities). |
| 4720 | A user account was created. |
| 4732 | A member was added to a security-enabled local group. |
| 4663 | An attempt was made to access an object (useful for identifying access to specific files or folders). |
| 4672 | Special privileges assigned to new logon. |

## Process-Related IDs

| Event ID | Description |
| :--- | :--- |
| 4688 | A new process has been created. This can be indicative of application or malware execution. |
| 4946 | A change has been made to the Windows Firewall exception list. |
| 7001 | Service start operations, helpful in tracking service activities, especially after a system compromise. |
| 7022 | Service hung on starting (services failing to start could be indicative of system issues or tampering). |
| 7045 | A service was installed on the system. |

## Alternative Utilities

The Windows Event Viewer is not the only utility that can be used to view Windows events. Other forensic suites, such as FTK and OSForensics, allow the import of .evtx files and provide additional filtering and viewing options.

![Alternative Utilities](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Alternative%20Utilities.png)

## Consider the Real World Scenario

* How might the analysis of Event Viewer logs contribute to understanding the extent and impact of the cyberattack by CipherClaw on FinanceFront's network?
* In what ways can correlating event IDs like 4624, 4625, and 4672 with data from other security systems enhance the identification of unauthorized access and data exfiltration?

## Knowledge Check

Which event ID in Windows Event Viewer indicates a successful logon?

A. 4624

B. 4720

C. 4688

D. 4672

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

What does event ID 4688 signify?

A. A user account was created.

B. A service was installed on the system.

C. A new process was created.

D. An account failed to log on.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Windows event logs are stored in text format and can only be displayed using Windows Event Viewer.

<details><summary>Answer</summary>
  <pre>
  False - Windows event logs are stored in a binary format (.evtx files) and can be viewed with forensic tools like FTK and OSForensic.
  </pre>
</details>

## Summary

* Windows Event Viewer uses a binary format for logs stored in .evtx files under C:\Windows\System32\winevt\Logs.
* The Event Viewer records various system activities, including startup/shutdown times, hardware/software issues, and security events.
* Forensic investigators look for signs of unauthorized access, system tampering, and malware activity in the Event Viewer.
* Logs can be filtered by event level, source, ID, and date range to identify specific types of events.
* Key event IDs include 4624 (successful logon), 4625 (failed logon), and 4672 (special privileges assigned), among others.
* Process-related IDs help in identifying application or malware execution and changes to the system, like 4688 (new process creation) and 7045 (service installation).
* Tools like FTK and OSForensics offer advanced capabilities for analyzing .evtx files, providing additional options for forensic examinations.

# Timeline Analysis and Reporting

## The Objective of Every Investigation

The objective of every investigation is to reconstruct events and provide clear, factual insights of an investigated event. For those events to become applicable for legal or disciplinary proceedings, they must also be put in a timeline and a report that can be explained to non-technical people who were not part of the investigation.

## Event Correlation

Putting events in a timeline can also reveal evidence that might otherwise go unnoticed, enabling the discovery of previously undetected events that seemed unrelated. Chronological organization can identify cause-and-effect relationships and temporal overlaps that can provide critical insights in various investigative contexts.

## Timeline Creation

Timeline creation in digital forensics is the process of arranging events in chronological order, which aids in understanding the sequence and timing of activities during an incident. This may include high-level information, such as the event start and end, but also minute details, such as file creation or the first remote login.

## Filesystem Timeline vs Super Timeline

| Aspect | Filesystem Timeline | Super Timeline |
| :--- | :--- | :--- |
| Definition | A chronological list showing when files were created, modified, or accessed in a filesystem. | An integrated timeline that combines file system activities with logs, registry data, and other system activities. |
| Mechanism | Chronologically tracks individual file activities. | Combines filesystem data with other system activities for a comprehensive view. |
| Difficulty | Easier and quicker to generate. | More complex to create and analyze. |
| Use | Useful for focused, file-specific investigations. | Essential for thorough, system-wide forensic investigations. |

## Super Timeline Creation Tools

Timeline creation can be achieved using forensic software such as Autopsy or a dedicated tool such as log2timeline.

Autopsy:
* Provides a graphical interface for timeline analysis.
* Integrates timeline creation with other forensic functionalities.
* User-friendly for beginners and intermediates.

log2timeline:
* Specializes in parsing logs to create a timeline.
* Command-line based, offering detailed control over inputs.
* Highly configurable for advanced users

## Creating a Timeline Using Autopsy

1. Open Autopsy, select "Create New Case," and enter case details.
2. Choose "Add Data Source" in the case, select the data type, and follow the prompts to add it.
3. Open the "Timeline" tool to view a chronological compilation of file system activities.
4. Apply filters in the Timeline for specific dates, file types, or keywords.
5. Analyze the visual timeline for patterns or anomalies in file events.

![Creating a Timeline Using Autopsy](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week4/Creating%20a%20Timeline%20Using%20Autopsy.png)

## Overcoming Tampering

While inconvenient, tampering can be evidence by itself and the indication of suspected manipulation of records in the report will be legally admissible. To overcome tampering, the systems must be pre-configured for remote logging or the logs must be backed up regularly. In such a case, even if the attacker manages to alter the local logs, remote backups remain intact.

## Consider the Real World Scenario

* In light of the complex cyberattack on FinanceFront Analytics, what challenges might arise when correlating data from different systems?
* How can investigators ensure that their reports are understandable to non-technical audiences while maintaining the integrity and technical accuracy of the evidence?

## Knowledge Check

Which of the following is a benefit of creating a timeline in digital investigations?

A. It increases the complexity of the investigation.

B. It can allow the linking of previously undetected events.

C. It is only useful for technical personnel.

D. It simplifies legal proceedings.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

On Windows systems, tampering with logs usually involves:

A. Editing files to make changes less noticeable.

B. Installing malware.

C. Creating new user accounts.

D. Deleting logs from the Event Viewer or events directory.

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

Anti-forensic measures are always successful in completely obliterating evidence of cyberattacks.

<details><summary>Answer</summary>
  <pre>
  False - While anti-forensic techniques can make detecting and analyzing cyberattacks more challenging, they cannot always completely erase all traces of the attack and might create noticeable "gaps".
  </pre>
</details>

## Summary

* Investigations aim to reconstruct events and provide factual insights for legal or disciplinary use.
* Chronological event organization reveals undetected events and cause-and-effect relationships.
* Timeline creation in digital forensics arranges events chronologically, including high-level and minute details.
* A filesystem timeline tracks file activities, while a super timeline combines these with other system activities.
* Tools like Autopsy and log2timeline assist in timeline creation, with Autopsy being more user-friendly.
* Anti-forensics involves log deletion or modification, but tampering itself can be evidence.
* Overcoming tampering requires pre-configured systems for remote logging or regular backup of logs.