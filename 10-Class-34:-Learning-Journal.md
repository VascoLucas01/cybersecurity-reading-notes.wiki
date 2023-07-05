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







