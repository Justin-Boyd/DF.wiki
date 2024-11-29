# Image Examination

Examination refers to the thorough and detailed analysis of digital evidence collected from various electronic devices. This process involves using specialized techniques and software to recover, authenticate, and investigate digital data to support or refute a hypothesis in a legal case.

## Why Examination Is Required

In a forensic investigation, the investigator aims to identify a single piece of evidence that may be relevant and that holds the key to understanding an incident. However, that information may be hidden deep within terabytes of cloned data. Examination is essential as it distills vast amounts of information down to actionable intelligence.

## Data on Digital Media

Computer data is represented in binary format, consisting of a sequence of zeros and ones that construct anything from simple text documents to complex software programs. An operating system interprets this binary information through its filesystem, which maps the data to a structured hierarchy of files and directories, allowing it to execute programs, open documents, and manage stored information coherently.

## What's On a Drive

For a computer to make sense of data, it relies on logical concepts and structures:
* Partition(s): Defined storage space on a hard drive that functions as a separate unit within the disk, enabling the organization of data into different sections.
* Sector(s): The smallest unit of data storage on a hard disk, traditionally 512 bytes in size, which is addressed and managed by the disk's firmware.
* Filesystem(s): An organized structure that a computer system uses to control how data is stored and retrieved on a storage device, acting as an index to manage files and directories.

## Storage Logic and Forensics

Understanding how digital media is stored has a lot to do with how forensic evidence is retrieved. Consider the following cases:
* If a document requires 100 sectors to be stored, and 1 O of those were overwritten, what happens to the rest of the sectors?
* If the OS uses a dedicated partition for caching data hidden from the user, is there still data to be retrieved from it?
* If the attributes describing a file change so that the file system does not recognize it, does it mean the data in the file no longer exists?

## Bypassing OS Limitations

The idea behind the examination is to bypass OS or application restrictions that obscure data and code. This may include:
* Data compression
* Data corruption
* Encryption
* Access control mechanisms

## Extracting Additional Artifacts

During examination, you can also extract metadata, logs, and additional artifacts from system files that are typically inaccessible or unreadable to the average user. This collection provides crucial information about user activities and system events.

## Mounting vs Examining an Image

There are two main ways to approach a disk image for investigation: Mounting it or examining it using forensic software.
* Mounting a disk image involves creating a virtual instance of the disk within the operating system, allowing it to be read and interacted with as if it were a physical disk.
* Loading the disk image into forensic software to analyze it in a way that preserves the integrity of the data and provides more functionality focused on discovery.

The method selected will depend on the intended investigation process.

## Mounting an Image

To forensically mount a disk image using OSFMount on Windows:
1. Open OSFMount.
2. Select the disk image file.
3. Choose the option to mount it as a virtual drive with read-only status to ensure data integrity.

Once mounted, the disk image is accessible as a read-only volume in Windows, allowing for forensic analysis without the risk of altering the original image.

![Mounting an Image](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/Mounting%20an%20Image.png)

## Mounting on Linux

On Linux, you can forensically mount a disk image by using tools like mount with the loop device and read-only options, ensuring the integrity of the image is preserved for analysis. For instance, you can use the following command to mount the disk image at /mnt/forensic_mount without allowing any write operations:

![Mounting on Linux](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/Mounting%20on%20Linux.png)

## Next Steps

By mounting a disk image, a forensic investigator can proceed to investigate the drive as if they are accessing a live system, including:
* Examining the directory structure and file.
* Looking into system artifacts like browser history files.
* Searching for specific terms that may be relevant to the investigation.
* Scanning for viruses, malware, or other malicious content.

## Consider the Real World Scenario

* How can a thorough examination of the compromised systems' drive images help the forensic team uncover the extent and impact of the security breach?
* When determining whether to mount a disk image or examine it using forensic software, what factors should the investigative team consider?

## Knowledge Check

What is the primary purpose of examination in a forensic investigation?

A. To repair the damaged systems.

B. To recover deleted files.

C. To identify relevant data and understand the incident.

D. To upgrade system security.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

What happens to the remaining sectors of a document if some sectors are overwritten?

A. The entire document is lost.

B. Only the overwritten sectors are affected.

C. The document automatically repairs itself.

D. The filesystem becomes corrupt.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Mounting a disk image as a virtual drive allows it to be altered and interacted with like a physical disk.

<details><summary>Answer</summary>
  <pre>
  False - When mounted as a virtual drive, especially in a forensic context, the disk image is set to read-only to ensure data integrity.
  </pre>
</details>

## Summary

* Detailed digital data analysis using advanced techniques and software is central to examination.
* Forensic examination aims to sift through large volumes of data to find relevant information.
* Computers use binary data organized and interpreted through a filesystem.
* Understanding how digital media stores data, including concepts like partitions, sectors, and filesystems, is crucial in forensics.
* Recognizing and overcoming challenges posed by OS limitations, such as data compression, corruption, and encryption, is essential in forensic analysis.
* Examination involves extracting inaccessible or unreadable metadata, logs, and artifacts to gather information about user activities and system events.
* To search for evidence on disk images, they must first be mounted securely in read-only mode both on Windows and Linux environments.

# Forensic Software and File Carving

## Using Forensic Software

When it comes to performing a more thorough investigation that requires recovering files or automating searches through file attributes, using forensic software is more suitable than mounting the images and searching through them manually.

## Forensic Software Examples

While there are many tools available, there are a few forensic toolkits that every examiner is likely to work with:
* Encase Forensic: An industry-standard tool used for acquiring and analyzing digital data from various types of media.
* FTK (Forensic Toolkit): Not to be confused with FTK lmager, is an integrated solution for digital investigations, known for its powerful analytics and reporting capabilities.
* Autopsy: An open-source platform that is often the front-end for the Sleuth Kit, which can analyze hard drives and smartphones.
* Magnet Axiom: A digital investigation platform that allows investigators to recover and analyze digital evidence from computers, mobile devices, and cloud services.

## Autopsy

Autopsy stands out in its category as it is an open-source platform, making it widely accessible for law enforcement, military, and corporate examiners without the cost barriers associated with some proprietary tools. Additionally, it offers a user-friendly interface coupled with powerful analytical capabilities, such as timeline analysis and keyword searching, which are complemented by a comprehensive set of plugins that extend its functionality for various forensic tasks.

## Unique Forensic Software Features

There are several reasons that make using forensic software a significant advantage in any investigation. They include:
* File Carving: The ability to recover files based on content patterns even if the file system metadata is missing
* Timeline Analysis: Forensic software ca111 correlate data from various sources to create a timeline of events
* Advanced Searching Capabilities: This includes the ability to search by keywords, hash values, patterns, or specific file metadata across the entire dataset.
* Reporting Tools: Forensic software often includes sophisticated reporting tools to document findings in a clear, organized, and court-admissible format.

## File Carving - Recap

File carving is a digital forensic process used to recover files from a data storage device without relying on the file system metadata, which might be corrupted or absent. This technique involves searching for data patterns or file signatures directly in the raw disk image and reconstructing files based on known file structures.

Note: This is the same principle PhotoRec uses when recovering deleted files.

## Search by Magic Bytes

File carving relies on identifying magic bytes in data bulks, even if they are not marked as a file, and attempting to process the following information accordingly.

| Header | File Type |
| :--- | :--- |
| FF D8 DD E0 00 01 4A 46 49 46 00 01 | jpg, jpeg |
| 50 4B 03 04 | zip, apk / jar, docx / xlsx / pptx |
| 89 50 4E 47 0D 0A 1A 0A | png |
| FF FB | mp3 |
| 43 44 30 30 31 | ISO |
| 4B 44 4D | VMDK |

## Reading Incomplete Data

Using magic bytes to identify a file type is straightforward; using it to carve data may result in incomplete files. However, since most file formats read information as a stream of data rather than as a structured object, even incomplete data can be enough to reconstruct parts of a file.

## File Carving in Forensic Software

File carving in forensic software like Autopsy provides an additional benefit not present in software such as PhotoRec; it can provide context to the image. Rather than only getting the recovered file, it can tell you where it was deleted from and any history that may be attached to it.

## Indexing and Classification

Another problem that tools like Autopsy solve is searching through large amounts of data. Forensic tools enable rapid search and filtering by indexing content while sorting data into categories, such as file type, creation date, or relevance to specific investigation criteria.

## Classification in Forensics

Even before AI became popular in everyday tasks, forensic software saw the benefit and utilized AI to effectively filter and categorize data, narrowing the search required. AI engines, by their nature, are particularly useful in identifying patterns. Therefore, they were embedded into tools like Encase Forensics and Magnet AXIOM to pre-process files and assign additional attributes based on the file context.

## Goggle Images

Google Images was among the first tools to make the functionality of object recognition and classification within images available to the public. Using image recognition, Google allows users to search for images based on recognized patterns rather than the file name, similar to things that are looked for in forensics.

## Cyberskills: Try it Yourself

Use Google's Vision AI to analyze images and understand how forensic software tags digital evidence.
1. [Open Google Cloud Vision](https://www.google.com/url?q=https://cloud.google.com/vision&sa=D&source=editors&ust=1732577725763328&usg=AOvVaw2Co4vJ9Z3oGmCJH5uGLZZr) and locate the "Try the API" section.
2. [Download the image of a messy desk](https://www.google.com/url?q=https://www.flickr.com/photos/camknows/3821001012/in/photostream/&sa=D&source=editors&ust=1732577725763750&usg=AOvVaw2pxitswyWt10hVSBXNEZfT) and upload it to the service.
3. Inspect the objects identified within the image (only a select few will be marked).
4. Analyze the labels that the AI assigns to the image (note that more objects are identified).
5. Switch to the "Text" tab and note any extracted text from the image.
6. Optional: Repeat the process with different images containing more or less objects.

## Consider the Real World Scenario

* How could the application of file carving techniques, especially those with the ability to provide image context, reveal critical information about the attackers' methods and the extent of compromised data?
* Considering the use of AI in tools like EnCase Forensics and Magnet AXIOM for data classification and pattern recognition, how might this technology have transformed digital forensic investigations?

## Knowledge Check

What is the primary function of file carving in digital forensics?

A. To recover deleted files based on their content patterns.

B. To enhance the quality of digital images.

C. To create data backups.

D. To encrypt sensitive files.

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

How does file carving software identify which data represents a file?

A. By searching for file extensions in the data.

B. By analyzing the data for file signature patterns.

C. By checking for file creation timestamps.

D. By examining metadata strings in the data.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Google Images was one of the first tools to make AI-powered pattern recognition available to the public.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Forensic software is crucial for in-depth investigations, especially for recovering files and automating searches.
* Common forensic tools include Encase Forensic, FTK, Autopsy, and Magnet AXIOM.
* Unique features of forensic software include file carving, timeline analysis, advanced searching capabilities, and sophisticated reporting tools.
* Autopsy is a notable open-source forensic tool with a user-friendly interface and powerful analytical capabilities.
* File carving is a process that recovers files based on content patterns, even without file system metadata.
* Unlike basic recovery tools, file carving in forensic software provides context and history for recovered files.
* Indexing and classification in forensic tools facilitate rapid searching and sorting of data.
* AI in forensic software helps with effective data filtering and categorization.

# Browser Forensics

## The Impact of Web Applications

Today, most of our daily activities, from communication and entertainment to shopping and working, are facilitated through web browsers, making them a central hub of personal and professional interactions. If in the past you would edit a document on your computer, today you are more likely to edit it on Office365 or Google Docs.

## Investigating the Browser

This technological change also impacts forensic investigations, shifting some of the attention from artifacts such as filesystem records to artifacts recorded in the browser. Browser forensics is a subset of digital forensic investigations that focuses on retrieving and analyzing data from web browsers to uncover user activities.

## Artifacts in the Browser

The browser relies on and stores a significant amount of data, including:
* Browsing History: URLs of websites visited, along with timestamps.
* Bookmarks: Saved links that may indicate user interests or intentions.
* Cookies: Data stored by websites to track users and their online behavior.
* Cache: Web pages and multimedia content saved locally to speed up loading times.
* Form Data: Information inputted into forms on web pages, such as searches or login details.

## Artifact Location

* Google Chrome: C:\Users\[username]\AppData\Local\Google\Chrome\User Data\Default
* Mozilla Firefox: C:\Users\[username]\AppData\Roaming\Mozilla\Firefox\Profiles\[profile folder] 
* Microsoft Edge / Internet Explorer: C:\Users\[username]\AppData\Local\Microsoft\Windows\WebCache\WebCacheV01.dat

## Dedicated Forensic Tools

There are forensic tools intended specifically for investigating browser history:
* NirSoft BrowsingHistoryView: A tool that aggregates browsing history from multiple browsers and allows users to view all browsing history in one interface.
* HstEx (History Extractor): A tool designed to recover deleted browsing history from the disk space allocated to live files.

## BrowsingHistoryView

BrowsingHistoryView by NirSoft is a software tool designed to provide users with a detailed view of their browsing history across multiple web browsers. It compiles browsing data from various sources like Internet Explorer, Mozilla Firefox, Google Chrome, and Safari into a unified interface, making it easier to track and analyze web activity. All the major forensic software manufacturers also support the examination of browsing history.

## Browsing History in Autopsy

1. Start by launching Autopsy and create or open a case. Choose 'Create New Case' or 'Open Recent Case' from the initial screen.
2. Add a data source to your case. This can be a disk image, local disk, or folder. Navigate to 'File' then 'Add Data Source' and follow the prompts to add your source.
3. Allow Autopsy to process the data. This can take some time depending on the size of the data source. Ensure that web history analysis is enabled in the ingest modules.
4. After processing, inspect the side menu and look for "Data Artifacts." Here, you'll find various categories of extracted data.
5. Look for the 'Web History' section. Click on it to view the extracted browsing history. This section will display the URLs visited along with timestamps and other relevant information.
6. Analyze the browsing history. You can sort, filter, and tag items as needed for your investigation.

![Browsing History in Autopsy](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/Browser%20History%20in%20Autopsy.png)

## Consider the Real World Scenario

* How might the evolution of web applications and the increasing reliance on browsers impact the strategies used in digital forensics, particularly in the context of a sophisticated cyberattack like the one at FinanceFront Analytics?
* Given the variety of data stored in browsers (history, cookies, cache, etc.), what challenges do forensic investigators face in distinguishing benign user activity from malicious actions performed by attackers?

## Knowledge Check

Which type of data is NOT typically stored by browsers?

A. Browsing history

B. Bookmarks

C. Antivirus logs

D. Cookies

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

What does NirSoft BrowsingHistoryView do?

A. Deletes browsing history.

B. Blocks malicious websites.

C. Aggregates browsing history from multiple browsers.

D. Inspects encrypted web traffic.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Autopsy software is only used to recover deleted files and does not support browsing history analysis.

<details><summary>Answer</summary>
  <pre>
  False - Autopsy is a versatile forensic tool that helps recover deleted files and also supports browser history analysis.
  </pre>
</details>

## Summary

* Nowadays, forensic investigations are increasingly focusing on browser data.
* Browsers store extensive data, including history, bookmarks, cookies, cache, and form data.
* Browser data is located in specific directories for different browsers.
* Specialized tools like NirSoft BrowsingHistoryView and HstEx are used in browser forensics.
* Autopsy is a forensic software that supports browser history analysis.
* Browser artifacts can provide insights into user behavior and potential cyberattacks.

# Anti-Forensics and Steganography

## Anti-Forensics

During an attack, adversaries often employ techniques to obstruct and hinder forensic analysis and investigations by erasing, altering, or hiding digital evidence. These techniques designed to make the recovery and analysis of digital evidence more complex.
* On Windows, tampering usually involves deleted logs from the Event Viewer or the events directory.
* On Linux, tampering is generally done by editing files to make the changes less noticeable.

## Altering Timestamps

A common tactic employed to disrupt a forensic investigation involves altering the timestamps of files manipulated by adversaries. If the forensic investigator relies solely on filtering recent dates, they risk overlooking files that date back years before the incident.

## Hiding Digital Evidence

Adversaries will also employ techniques such as compressing executables, mimicking legitimate file names and types, or applying steganography to hide evidence and malicious files to evade detection. This challenges investigators who must detect and look past those techniques.

## Steganography

Steganography is an umbrella term for techniques used to conceal information by embedding it within another seemingly innocuous file or message. It is a form of obscurity where the existence of the encoded information is intended to remain undetectable to observers aside from the intended recipients.

## Hiding in Plain Sight

The idea of steganography is to leverage how the data is interpreted by computers or humans to make it invisible unless intentionally looked for. For example, the NTFS file system, the default in Windows, actually views files as data streams, and while the file explorer only shows the a file's main data stream, there could be many more.

## Alternate Data Streams (ADS)

Alternate data streams (ADS) are a feature of the NTFS file system that allows the attachment of hidden data to an existing file without affecting its functionality or size, as displayed in most file browsers. Browsers use this feature to mark newly downloaded files as suspicious without actually changing the file.

## Creating ADSs

Alternate data streams are intended for the ruse of the computer rather than for humans, so they are not visible in a file explorer; however, if the command prompt is used, accessing an ADS is as simple as adding a column after a filename and specifying the stream name. By doing so, they will read and write data to the specified stream, otherwise invisible to the user.

![Creating ADSs](https://github.com/Justin-Boyd/DF/blob/main/Images/Weeks/Week3/Creating%20ADSs.png)

## Practical Steganography

In practice, ADS is a fairly known feature and the data is still intact so it is easily recognized by forensic software that can detect hidden streams automatically as the filesystem is analyzed. In practice, adversaries use more complex techniques, such as hiding individual bytes that are supposed to represent text inside image files.

## Steganography Tools

Utilizing steganography is often a complex task that cannot be done manually and requires specific software or code. Some of the publicly available tools include:
* Steghide: A tool that is often used for embedding data within audio files or images.
* OpenStego: An open-source software that is widely used to hide data within image files.
* DeepSound: An audio steganography tool that hides data in music tracks.

## The Complexity of Steganography

While embedding a text file within the bits of an image or exploiting the human eye's insensitivity to subtle color variations might seem complex, steganography can go even further. Steganographic techniques can employ cryptographic algorithms to encrypt the message and then weave it into complex digital structures like audio frequencies, ensuring the hidden data evades detection even under rigorous forensic analysis.

## Beating Anti-Forensics

Identifying steganography and other anti-forensic techniques is challenging; forensic analysts must look for and suspect any anomalies and statistical irregularities that may indicate the presence of hidden information. This includes:
* Inconsistent timestamps or logs.
* Irregularities in data.
* Suspicious communication patterns.
* Uncommon programs or software.

## Consider the Real World Scenario

* How might the use of steganography impact the forensic investigation at FinanceFront Analytics and what strategies could be employed to effectively uncover hidden data?
* In light of the sophisticated anti-forensic techniques likely employed in this breach, what are the implications of maintaining the integrity of digital evidence?

## Knowledge Check

What can altering file timestamps result in during a forensic investigation?

A. More accurate data analysis.

B. Increased file size.

C. Missing vital evidence when filtering by recent dates.

D. Faster data recovery.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

What is steganography primarily used for?

A. Data compression.

B. Enhancing image quality.

C. Concealing information within another file or message.

D. Speeding up data processing.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Steganography is easily detectable by standard forensic software.

<details><summary>Answer</summary>
  <pre>
  False - Steganography can be quite complex and may require the use of specialized tools.
  </pre>
</details>

## Summary

* Anti-forensics involves techniques that hinder forensic analysis by erasing, altering, or hiding digital evidence.
* Altering timestamps is a tactic used to mislead investigators.
* Hiding digital evidence can include tactics like file name mimicry or steganography.
* Steganography is the technique of hiding information within another file or message.
* Hiding in plain sight refers to using data interpretation methods to conceal information.
* Alternate data streams in NTFS allow hidden data attachment to files without visible changes in file browsers.
* Creating ADSs involves using command prompts to access hidden data streams.
* Practical steganography involves complex methods like embedding data in image files. Steganography tools like StegHide embed information in files.
* Complexity in steganography can include cryptographic techniques and embedding in digital structures.
* Overcoming anti-forensics requires attention to anomalies and irregularities that might indicate hidden information.
