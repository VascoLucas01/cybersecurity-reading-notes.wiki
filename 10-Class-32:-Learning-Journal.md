# **Introduction**

[Date: 2023/06/30]

In this Class 32: Learning Journal, I am going to talk about the main ideas/concepts covered in the malware traffic analysis lecture.

# **Today I Learned**

## **Malware Traffic Analysis**

Malware incidents leave a bread crumb trail; logs and packets.

What have you been practicing doing?

* Log generation and ingestion
* Packet capture

We can use behavior patterns to spot suspicious activities.

We can pinpoint "invisible" threats.

Ultimately, minimize damage and profit loss.

Traffic analysis consists of capturing network traffic into a packet capture (PCAP) file, then analyzing that file.

In part of an investigation, answer who what when where and why.

Packets may contain valuable IoCs (Indicactor of compromise) that tell us:

* what happened?
* Identified after the attack took place
* Alerts, system log entries, files
* These are the "breadcrumbs" that lead to detection

![imagem](https://github.com/VascoLucas01/cybersecurity-reading-notes/assets/110473841/64fbabff-da05-41a8-84d9-7a24865b6b0f)

An indicator of attack is similar to an IoC but is instead a forensic analysis of attack taking place right now.

* Answer "what is happening and why?"

OpenIOC is a framework that attempts to standardize the workflow of reporting IOCs.

* Initial leads
* IOC Creation
* Deploy IOC
* Identify Suspect Systems
* Preserve/Collect Evidence
* Analyze data

CybOX is a standardized language for encoding and communicating high-fidelity information about cyber observables.

* CybOX is to IoC as SQL is to relational database transactions.

