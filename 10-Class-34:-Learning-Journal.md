# **Introduction**

[Date: 2023/07/05]

In this Class 34: Learning Journal, I am going to talk about the main ideas/concepts covered in forensics with autopsy lecture.

After that, I am going to make a refletion based on the question referred at the end of this page.


# **Today I Learned**

## **Digital Forensics**

Why digital forensics?

* Answer the question: "What happened on this device?"

Digital Forensics & Incident Response (DFIR) is a multidisciplinary profession that focuses on identifying, investigating , and remediating computer network exploitation.

In a digital forensics investigation, investigators recover documents, photos, emails and files from computer systems, hard drives, and devices.

* Commonly a part of cyber crime investigation
* Examine computer systems to find evidence of illegal activity
* Forensics specialists also assist with network breaches in DFIR role

![imagem](https://github.com/VascoLucas01/cybersecurity-reading-notes/assets/110473841/3a9cac9c-3122-401d-8c29-e53a8c428b61)

What are the stages of a digital forensics investigation?

* Planning
* Identification and preservation (it is supposed that the data remain secure): The first rule of digital forensics is to preserve the original evidence; Protect original copies of data by making copies first; Integrity is everything;
* Analysis: construct a timeline of events; Build a picture of what happened
* Documentation: Record, date & sign
* Presentation: Present your findings without any bias or partially 

## **Data Volatility**

Why is data volatility relevant to forensics?

* Volatile data can be permanently lost due to mishandling of evidence: RAM, CPU cache

How do forensic investigators handle non-volatile memory (e.g. hard drives)?

* Follow specific procedures designed to preserve evidence integrity

## **Hard Disk Copy**

DD files (with the .dd file extension) are data containers created by hard drive copy tools.

In Linux, DD utility uses the following command to create a dd image file:

* dd if=/dev/hdr of=mydisk.dd
* mydisk.dd is a name of the destination file

In Windows, DD utility uses the following command to create a dd disk image:

* dd.exe if=\\.\PhysicalDrive0 of=d:\images\PhysicalDrive0.dd

## **File Types**

A file with the DAT file extension is usually a generic data file that stores information specific to the application it referes to

* Sometimes you'll find them by themselves but often they're with other configuration files like DLL files

A file with the JPG file extension is an image file.

## **Autopsy**

Autopsy is an open source forensics platform that comes bundled in FLARE VM.

* Analyze mobile devices and digital media
* Used in law enforcement, national security, litigation support, and corporate investigation

Why use Autopsy over manual file navigation?

* Multi-user cases, timeline analysis, registry analysis, keyword search, email analysis, media playback, EXIF analysis, malicious file detection.

## **Continued Study**

The Computer Hacking Forensic Investigator (CHFI) from EC-Council is a digital forensics certification.

* Vendor-neutral
* Crime investigation process, emphasizing on proper collection, handling, and preservation of digital evidence

GIAC Certified Forensic Analyst (GCFA) is an advanced digital forensics certification that certifies cyber incident responders and threat hunters in advanced skills needed to hunt, identify, counter, and recover from a wide range of threats within networks.








