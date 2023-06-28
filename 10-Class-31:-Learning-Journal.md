# **Introduction**

# **Today I Learned**

## **Careers in Threat Hunting**

Threat hunters proactively search for cyber threats that are lurking undetected in a network. 

* Hunters are experts on Tactics, Techniques, and Procedures (TTPs)
* Highly knowledgeable of IT environments, malware attack vectors, and threat actors

Avg. US salary

* Entry level $63,446
* Experienced $99,730

## *Threat Hunting**

![imagem](https://github.com/VascoLucas01/cybersecurity-reading-notes/assets/110473841/4016529a-9c24-4a74-9fc0-9f20758b2e8f)

SQRRL developed the Threat Hunting Loop, a four-stage model for successful threat modeling.

* A hunt starts with creating a hypothesis about an observed activity
* Hypotheses are investigated via various tools and techniques
* Tools and techniques uncover new malicious patterns of behavior and adversary TTPs
* Successful hunts form the basis for informing and enriching automated analytics

## **Indicators of Compromise**

![imagem](https://github.com/VascoLucas01/cybersecurity-reading-notes/assets/110473841/ebc88a16-f75b-4572-97fc-75aac706a2ca)

Indicator of compromise (IoC) is a forensic term that refers to the evidence on a device that points out to a security breach.

The Pyramid of Pain depicts how much pain it will cause the adversary when you are able to deny IoCs to them.

## **YARA**

YARA is a boolean logic pattern matching system used in:

* Digital forensics
* Incident response
* Reverse engineering
* Threat hunting

Open source.

Works on many OS.

Targets files.

Used in many tools you might not expected.

* SIEM
* IDS
* Antimalware/Antivirus

A YARA rule checks whether the target file meets the rule or not.

Syntax:

* Text strings
* Hexadecimal
* Regular expressions (regex)

## **Portable Executables**

The Portable Executable (PE) format is a file format for executables, object code, DLLs and others used in 32-bit and 64-bit versions of Windows OS.

* Example: notepad.exe; cmd.exe

Based on your friday challenge activity, what is the significance of a .exe file in the security context?

## **ClamAV**

How can YARA rules be practically applied to defensive SecOps?

Clam AntiVirus (ClamAV) is an open source antimalware toolkit:

* Design to scan files quickly
* Great for email gateway scanning
* Maintains a signed malware signatures database
* Supports the YARA engine: YARA rules can either complement or replace the ClamAV signatures database; ClamAV can decompress an archived file and run the YARA engine on it.


