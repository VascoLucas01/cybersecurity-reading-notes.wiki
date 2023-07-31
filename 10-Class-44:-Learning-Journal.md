# **Introduction**

# **Today I Learned**

## **OSCP**

Offensive Security Certified Practitioner (OSCP) is an industry certification offered by the creators of Kali Linux.

* Most popular offensive security certification recognized in the industry and demanded in job listing; think "the CISSP of pentesters"
* 24-hour time limit
* Hands-on penetration test
* Isolated network
* Points are awarded for each compromised host, based on host difficulty and level of access obtained

## **OpenVPN**

OpenVPN is the main client VPN software you'll use to connect to pentesting networks.

Pentesting traffic MUST be contrained to encrypted VPN connections - Keep yourself out of trouble.

Server Message Block (SMB) is typically used with NetBIOS over TCP/IP over UDP ports 137, 138 or TCP 137, 139.

* Version 1, 2, and 3
* Multiple versions selectable in Windows 10 but legacy SMB disabled by default, e.g. SMBv1 

### **NetBIOS is a legacy small network protocol.

* Name service for name registration and resolution (ports: 137/udp and 137/tcp)
* Datagram distribution service for connectionless communication (port: 138/udp)
* Session service for connection-oriented communication (port 139/tcp)

## **Noise Simulation**

What can I do to simulate "noisy" attacks on a network? How do I know if I'm being discreet?

* This is where you'll need to bring concepts together from earlier in the course
* Setup threat detection controls on a lab environment to look for your attacks
* Watch SIEM, IDS while you perform noisy attacks, and you'll observe alerts

## **Autorecon**

Autorecon is a custom scanner tool designed to save you precious time during the enumeration phase of pentesting.

* If noise is not a concern, use it to expedite CTFs or noisy pentests
* Probably not a great idea if you're trying to be discreet

Is Autorecon allowed on the OSCP?

* Yes! Automated enumeration tools are allowed



### **Remmina**

Remmina is a software that allowss Linux systems to utilize Microsoft Remote Desktop Protocol (RDP) out to other systems.

* Similar tools include VNC, etc.

Use Remmina if you need to RDP from a Linux box to a Windows box during the final project.