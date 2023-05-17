# **Introduction**
***

[Date: 2023/05/17]

In this Class 14: Learning Journal, I am going to talk about the main ideas/concepts covered in the intrusion detection lecture.

After that, I am going to make a refletion based on the question referred at the end of this page.

# **Today I Learned**
***

## **Intrusion Detection**

What's the purpose of an IDS?

* Detect and prevent intrusions in real time on a network
* Allows defenders to customize defensive detection rules

When should an IDS be deployed?

* Private networks with high value assets
* Adequate SecOps coverage to configure rules and respond to IDS alerts

What is an IDS?

* An Intrusion Detection System (IDS) (also known as NIDS) is deployable security system that uses rules to detect suspicious activity on a network.
* An Intrusion Prevention System (IPS) (also known as NIPS) is similar, except it attempts to prevent the network traffic in addition to detecting it using rules.

IDS products

* Snort
* Suricata
* Trend Micro Deep Security

What is Snort? 

Snort is an open source NIPS, capable of performing real-time traffic analysis and packet logging in IP networks.

* Protocol analysis
* Content searching/matching
* Detects: Probes; Bubber overflows; Stealth port scans (performed with NMAP and other discovery tools); CGI attacks; SMB probes; OS fingerprinting attempts 

Where can an IDS be deployed?

* Standalone appliance/VM
* Integrated into cloud IaaS provider's systems
* Installed on a router/firewall appliance such as pfSense

Types:

* Behavioral detection
* Signature-based detection

Packet logging:

* Snort can be run as a packet logger
* Novel attacks do not exhibit known signatures in traffic
* Novel attacks require traffic inspection before a new IDS rule is generated.
* This is exactly how the default publicly-available Snort rules are created.

A host-based intrusion detection system (HIDS) is an IDS capable of monitoring and analyzing the internals of a computing system as well as the network packets on its network interfaces.

Ideally deployed in conjuntion with a NIDS to capture traffic that slipped past the NIDS.

OSSEC

* Open source HIDS
* Log-based IDS
* Rootkit and malware detection
* Active response
* Compliance auditing
* File integrity monitoring
* System inventory

Splunk can be integrated with OSSEC using Splunkbase.

Exaple Product: OSSEC

How does Snort work?

* Detects network baseline traffic
* Uses rules to detect network anomalies

Network topology

* Snort requires a span port (traffic mirroring) for its sniffer interface
* PfSense supports traffic mirroring, as implemented in Ops 301

Setting up Snort:

* First test if Snort is installed with snort -V
* Once Snort is installed, configure it by editing the snort.conf file in /etc/snort/snort.conf
* Basic settings are in snort.conf; Set your network address first
* Rules are found in /etc/snort/rules/local.rules






PROBES: REQUEST INFORMATION


# **Reflection**
***