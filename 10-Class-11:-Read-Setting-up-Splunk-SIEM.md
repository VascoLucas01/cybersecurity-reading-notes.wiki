# **Introduction**
***

Cybersecurity automation is the use of technology to streamline and automate security tasks and processes within an organization's IT environment. This can include tasks such as vulnerability scanning, patch management, and security monitoring, among others. The goal of cybersecurity automation is to increase efficiency, reduce manual errors, and free up security personnel to focus on more strategic tasks.

Automated incident response is a process that uses technology to detect, analyze, and respond to security incidents in real-time. With automated incident response, organizations can quickly identify and mitigate threats, reducing the risk of damage caused by cyber attacks. By automating the incident response process, organizations can respond faster and more effectively to potential security breaches, limiting the potential impact of a cyber attack.

About the first topic, cybersecurity automation, I will base myself on an article that can be found [here](https://www.forbes.com/sites/forbestechcouncil/2019/08/20/is-cybersecurity-automation-the-future/?sh=3e681282589c). Additionally, about the second and last topic, automated incident response, I will base myself on another article that can be found [here](https://cybersecurity.att.com/blogs/security-essentials/automated-incident-response-in-action-7-killer-use-cases).

# **Is Cybersecurity Automation The Future?**
***

By automating repetitive tasks, individuals and businesses can focus on more productive activities and foster innovation, leading to a more resilient organization from a cybersecurity perspective. As malicious attackers continue to expand their targets, organizations must be prepared to implement automated cybersecurity solutions to combat these threats. However, increased automation also leads to increased complexity in an organization's information systems, making it even more important to have effective cybersecurity measures in place.

## **What Is Cybersecurity Automation?**

The section discusses the use of automation tools in cybersecurity and provides examples of how they can be implemented. The use of vulnerability management products that automatically detect and scan devices on an enterprise network to identify defects and remediate them is one example. The article also mentions new automation practices, such as security automation and orchestration (SOAR) products, robotic process automation (RPA), and custom-developed software and code. These tools interact with an organization's instrumentation to gather intelligence, perform analysis, and take automated action or prompt a team member to take further action. RPA tools have seen a significant increase in adoption in HR and finance fields but can also be leveraged by cybersecurity teams. Custom-developed software and code can automate all manner of analyses and is often used for niche or specific challenges.

## **Why Cybersecurity Automation?**

The article highlights the increasing technical complexity of organizations as they undertake digital transformation activities. This creates a larger attack surface, making it more challenging to defend against cyber threats. Many organizations still rely on manual inspection of systems and data, which is becoming increasingly ineffective in the face of modern threats. The article argues that cybersecurity automation can help organizations address these challenges by providing more robust and repeatable processes to protect against potential cyber threats. By automating cybersecurity processes, organizations can ensure they are more resilient and better equipped to handle the growing digital footprint of the enterprise.

## **What Is The Benefit Of Automation?**

The adoption of automation in organizations is not just a trend, but a necessary measure to optimize cybersecurity practices. By automating mundane and repetitive tasks, cybersecurity teams can devote their efforts to more complex and critical activities. This results in improving the overall risk posture of the organization. Automation also enables cybersecurity practitioners to focus on projects such as engineering and architecture, where they can design and implement cybersecurity strategies that include initiatives like zero trust and cyber hygiene. Additionally, automation can identify deficiencies in the enterprise environment, allowing technical and mission teams to remediate them in a more repeatable and actionable manner. As automation becomes more integral to the cybersecurity program, there will be a need for dedicated resources to handle ongoing and iterative automation design and implementation. Overall, automation can help organizations efficiently manage their cybersecurity practices, optimize their resources, and reduce risk.

# **Automated Incident Response**
***

## **Everything You Need To Know About Automated Incident Response**

The article discusses the benefits of automated incident response capabilities for IT security teams in responding to threats and intrusions. It provides an example scenario of an IT security team responding to a new variant of WannaCry ransomware and highlights the potential difficulties of manual response methods. With automated incident response tools, IT security teams can quickly and effectively respond to threats with less manual work. The article also includes seven use cases for incident response automation in action, comparing them to manual response methods. The text emphasizes the importance of incident response automation for improving incident response processes and saving time for higher priorities. The article encourages readers to consider the potential impact of automated incident response capabilities for their own organization's incident response processes and timelines.

### **Example 1: One of your users interacts with a malicious IP address. You need to update your firewall to block the IP.**

The example explains how firewalls have limitations as they are not connected to other security tools, and their rules are not always updated to address the latest threats. This can lead to delays in incident response processes. To address this issue, organizations can use automated incident response tools that can automatically update firewalls to block malicious IPs as they are detected. For instance, USM Anywhere can detect traffic to and from an external IP address that is known to be malicious and instruct Palo Alto Networks firewalls to block or isolate the IP address. This automated process can save time and improve incident response.

### **Example 2: One of your systems has been infected with malware. You need to limit the damage and find out how many systems are vulnerable before it spreads.**

The example discusses the limitations of manual processes when it comes to containing and investigating malware intrusions, which can be time-consuming and overwhelming. Furthermore, noisy alarms from security solutions may cause significant damage before detection. To address these issues, the article recommends using automated incident response tools such as orchestration and automation tools that can automatically perform actions such as fetching additional forensics data, disabling networking on an infected system, running automated vulnerability scans, and isolating at-risk systems to speed up the process. By automating the incident response activities that do not affect business operations, security teams can work faster and more efficiently.

### **Example 3: You’ve contained a breach, but what was the scope of the damage? Whether for compliance purposes or just to understand what happened, you need to investigate.**

The example discusses the importance of understanding the scope of a breach and how it affects an organization. The process of identifying a breach typically involves manually searching for relevant information by reviewing each system's events and logs. However, using a solution with log management capabilities, such as USM Anywhere, can make this process more efficient. USM Anywhere aggregates events and logs from across all systems and networks, enabling users to search for relevant events and alarms using powerful search and filtering capabilities. The Forensics and Response App within USM Anywhere also allows users to obtain additional forensic data from specific systems in just a few clicks.

### **Example 4: One of your systems interacts with a Command & Control server for a remote administration tool (RAT). You need to block any further communication with the malicious domain.**

The example discusses the need to take quick action when a malicious domain is detected by an intrusion detection system (IDS). While the manual process of blocking a domain involves copying it to a blocked list, automation can be used to block a domain automatically. In this case, USM Anywhere can send the IP or domain information of the malicious host to Cisco Umbrella to prevent any communication with that domain from any system or employee.

### **Example 5: Breaking news: New ransomware has emerged that exploits a vulnerability in a common Operating System. You need to know if your systems are vulnerable and, if so, take action.**

The manual work involved in securing an organization can be daunting, especially when it comes to dealing with new ransomware variants and protecting assets. This can cause panic, particularly when there is a lack of visibility into the state of security across the infrastructure. Automation can help by incorporating actionable threat intelligence updates into the security plan, keeping it up-to-date with the latest vulnerabilities and threats without requiring manual research or threat detection rule setup. Automated vulnerability scans scheduled at regular intervals enable organizations to remain aware of at-risk systems as new vulnerabilities emerge, either by patching them or limiting their exposure to the rest of the network. Built-in asset discovery and vulnerability assessment capabilities in products like USM Anywhere ensure that all assets are continually discovered and scanned. By the time news of new malware breaks, organizations can be confident they know their level of risk exposure.

### **Example 6: A breach occurs in one of your environments. You have a team of people handling the investigation, but you (and they) need to keep track of the incident response activities they’re taking on.**

The incident response can be complex and challenging for a team of security analysts, even with automation tools. It involves various actions, and without a way to track IR activities, it can lead to a waste of time and effort. It is common to lose track of key priorities or focus on the wrong tasks, which can be detrimental to the team's efforts. However, some solutions can help keep track of the team's IR efforts. In USM Anywhere, you can apply a label directly inside an alarm to identify whether a task is open or closed, or which analyst is working on it. Additionally, you can open a ticket in ServiceNow without leaving the USM Anywhere interface or use email alerts to generate a ticket within other systems, saving time and reducing wasted effort.


### **Example 7: You detect ransomware activity on a server storing critical customer data – and the alarm occurs in the middle of the night.**

The example discusses how one-size-fits-all security automation is impractical and potentially disruptive for each organization that has its unique infrastructure needs and priorities. The right automated incident response tools can be tailored to protect the most critical data of an organization. The article provides an example of how a rule can be set up to automatically disable networking to contain the intrusion and protect data if evidence of ransomware appears on a particular server. Additionally, for a business-critical server that can’t be shut down, an automated notification can be sent via email or SMS to the cell phone of an authorized personnel. Organizations retain control of when and how to apply these rules based on their specific security needs.

# **Security Orchestration: Finding the Right Solution for Your Organization’s Needs**
***

The last topic discusses the importance of automated incident response capabilities for organizations. Manual incident response processes can be time-consuming, and security professionals may not have the time to waste when it comes to addressing security incidents. The right automated incident response tools can help accelerate the incident response process, reducing potential damage to the organization and its customers. USM Anywhere consolidates incident response activities with other security monitoring and compliance management needs, providing essential capabilities such as asset discovery, vulnerability scanning, intrusion detection, behavioral monitoring, SIEM, and log management. The solution allows managing incident response activities within other technologies such as Cisco Umbrella, Palo Alto Networks next-generation firewalls, ServiceNow, Carbon Black, and more.

# **Questions**
***

## **1. How would a security team benefit from implementing a SOAR solution?**

A security team would benefit greatly from implementing a SOAR (Security Orchestration, Automation, and Response) solution as it helps to streamline and automate their security operations. SOAR solutions enable security teams to integrate disparate security technologies and automate response actions, which saves time and effort. By automating routine tasks, such as threat detection and response, security teams can focus on more complex and strategic security activities, which can significantly reduce the risk of security incidents. SOAR solutions can also help to enhance collaboration across the security team and other departments, such as IT, by providing a centralized platform to manage incidents and share information. Additionally, SOAR solutions can provide real-time insights and reporting on security operations, which can help to demonstrate the value of security investments to key stakeholders within the organization.


## **2. Explain how a SOAR solution fits into the Incident Response process.**

A SOAR solution fits into the Incident Response process by providing automated and orchestrated incident response workflows. When an incident occurs, a SOAR solution can automatically detect and triage the incident, collect and analyze relevant data from various security tools, and provide a standardized response based on predefined playbooks or policies. SOAR solutions can integrate with various security tools, including SIEM (Security Information and Event Management) systems, threat intelligence platforms, endpoint detection and response solutions, and others, to collect and analyze data in real-time. The SOAR solution can then initiate response actions, such as isolating a compromised system, blocking malicious traffic, or disabling a user account, based on predefined playbooks or policies. Throughout the incident response process, the SOAR solution can also provide collaboration and communication tools to enable effective communication and coordination among the incident response team. 
