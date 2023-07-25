# **Introduction**

In this Class 41: Read Reconnaissance it will be addressed the pentesting main purpose, their stages, and some methods used. It is based on an article that can be accessed [here](https://www.imperva.com/learn/application-security/penetration-testing/).

# **What is penetration testing?**

A penetration test, or pen test, is a simulated cyber attack conducted on a computer system to identify exploitable vulnerabilities. It can target various application systems, including APIs and frontend/backend servers, to uncover weaknesses like unsanitized inputs vulnerable to code injection attacks. Penetration testing is often used alongside a web application firewall (WAF) to enhance security. The results of the test offer valuable insights that can be used to adjust WAF security policies and address any detected vulnerabilities.

# **Penetration testing stages**

The pen testing process can be broken down into five stages.

![imagem](https://github.com/VascoLucas01/cybersecurity-reading-notes/assets/110473841/688b27b3-68b3-49cc-a595-92f7b7bfee96)

## **1. Planning and reconnaissance**

The first stage involves:

* Defining the scope and goals of a test, including the systems to be addressed and the testing methods to be used.
* Gathering intelligence (e.g., network and domain names, mail server) to better understand how a target works and its potential vulnerabilities.

## **2. Scanning**

The next step is to understand how the target application will respond to various intrusion attempts. This is typically done using:

* Static analysis – Inspecting an application’s code to estimate the way it behaves while running. These tools can scan the entirety of the code in a single pass.
* Dynamic analysis – Inspecting an application’s code in a running state. This is a more practical way of scanning, as it provides a real-time view into an application’s performance.

## **3. Gaining Access**

This stage uses web application attacks, such as cross-site scripting, SQL injection and backdoors, to uncover a target’s vulnerabilities. Testers then try and exploit these vulnerabilities, typically by escalating privileges, stealing data, intercepting traffic, etc., to understand the damage they can cause.

## **4. Maintaining access**

The goal of this stage is to see if the vulnerability can be used to achieve a persistent presence in the exploited system — long enough for a bad actor to gain in-depth access. The idea is to imitate advanced persistent threats, which often remain in a system for months in order to steal an organization’s most sensitive data.

## **5. Analysis**

The results of the penetration test are then compiled into a report detailing:

* Specific vulnerabilities that were exploited
* Sensitive data that was accessed
* The amount of time the pen tester was able to remain in the system undetected

This information is analyzed by security personnel to help configure an enterprise’s WAF settings and other application security solutions to patch vulnerabilities and protect against future attacks.

# **Penetration testing methods**

## **External Testing**

External testing involves conducting penetration tests on the assets of a company that are accessible from the internet, such as the company's web application, website, email servers, and domain name servers. The objective is to identify and exploit vulnerabilities in these publicly visible assets to gain unauthorized access and extract valuable data. The focus is on assessing the security of systems that potential attackers can target from outside the organization's network perimeter.

## **Internal Testing**

In internal testing, a tester with authorized access to an application behind the organization's firewall simulates an attack from a malicious insider. This doesn't necessarily mean simulating a rogue employee; it could involve an attack scenario where an employee's credentials were stolen through methods like a phishing attack. The goal is to assess the effectiveness of internal security controls and identify potential threats from within the organization's network.

## **Blind Testing**

Blind testing involves the tester being provided only with the name of the targeted enterprise. The security personnel have little to no prior knowledge of the test, and they are unaware of the specifics of the simulated attack. This type of testing provides a real-world perspective of how an actual attack would unfold, allowing security personnel to respond and defend against unexpected threats in real-time.

## **Double-Blind Testing**

Double-blind testing takes the concept of blind testing one step further. In this case, even the security personnel are unaware that a penetration test is being conducted. As a result, they have no opportunity to prepare or bolster their defenses before the simulated attack occurs. This type of testing helps organizations assess their readiness to respond to unanticipated cyber threats and helps identify potential weaknesses in their incident response procedures.

## **Targeted Testing**

In targeted testing, both the penetration tester and the organization's security personnel work collaboratively and keep each other informed of their actions and progress. The objective is to provide the security team with real-time feedback from the perspective of a hacker. This type of testing serves as a valuable training exercise, allowing the security team to understand the tactics and techniques used by attackers and to strengthen their defensive measures based on the insights gained during the exercise.

# **Penetration testing and web application firewalls**

Penetration testing and Web Application Firewalls (WAFs) are distinct but complementary security measures.

* Penetration testing often relies on WAF data (excluding blind and double-blind tests) to identify and exploit vulnerabilities in web applications.
* WAF administrators can use the insights from penetration tests to update configurations and strengthen defenses against the discovered weak spots.
* Penetration testing fulfills compliance requirements for security audits, such as PCI DSS and SOC 2. While some standards may mandate the use of a certified WAF (e.g., PCI-DSS 6.6), penetration testing remains valuable for its benefits and its ability to enhance WAF configurations.

# **Questions**

## **1. How are the stages of a pen test very similar to those of the Cyber Kill Chain?**

The stages of a penetration test and the Cyber Kill Chain are similar in that they both follow a systematic approach to understanding and countering cyber threats. Here's a comparison of the stages in both processes:

1. Reconnaissance:

* Penetration Test: In this stage, the penetration tester gathers information about the target organization, its systems, and potential attack vectors. This includes publicly available information, network scanning, and other passive data gathering techniques.
* Cyber Kill Chain: In the reconnaissance phase of the Cyber Kill Chain, threat actors collect information about their potential targets, such as identifying vulnerabilities, key personnel, and network architecture. This information helps them plan their attack strategy.

2. Weaponization:

* Penetration Test: In this phase, the tester identifies and prepares the tools and techniques needed to exploit the vulnerabilities discovered during the reconnaissance phase.
* Cyber Kill Chain: In the weaponization stage, attackers create or acquire the actual malware, exploits, or other malicious tools necessary to carry out the attack.

3. Delivery:

* Penetration Test: During delivery, the penetration tester attempts to deliver the prepared payloads, whether they are exploits or social engineering attacks, to the target systems.
* Cyber Kill Chain: In the delivery stage, attackers deploy the malware or use the social engineering tactics to deliver their malicious payload to the target's network or systems.

4. Exploitation:

* Penetration Test: In this stage, the penetration tester attempts to exploit the vulnerabilities identified earlier to gain unauthorized access to the target systems.
* Cyber Kill Chain: In the exploitation phase, attackers execute the payload delivered during the previous stages to compromise the target systems.

5. Installation:

* Penetration Test: After successful exploitation, the penetration tester establishes a foothold within the target systems, maintaining access for further assessment.
* Cyber Kill Chain: In the installation stage, attackers establish persistence on the compromised systems and maintain control over them.

6. Command and Control (C2):

* Penetration Test: The penetration tester may emulate C2 activities to demonstrate the potential impact of an attacker controlling compromised systems.
* Cyber Kill Chain: In the C2 phase, attackers set up communication channels to control the compromised systems remotely and exfiltrate data.

7. Actions on Objectives:

* Penetration Test: In this final stage, the penetration tester demonstrates the potential consequences of a successful attack, which may include data theft, system manipulation, or other impacts on the target organization.
* Cyber Kill Chain: The actions on objectives phase involves the attackers achieving their primary goals, such as exfiltrating sensitive data, disrupting operations, or causing other damage.

While the primary objectives of a penetration test and the Cyber Kill Chain (used by threat actors) may differ, the stages in both processes are similar in terms of the systematic approach to understanding, exploiting, and achieving their respective goals within a network or system.


## **2. Your manager has asked you to explain the benefits of a pentest to the company’s leadership. How would you lead this conversation?**

When discussing the benefits of a penetration test (pentest) with the company's leadership, it's essential to frame the conversation in a way that emphasizes the value it brings to the organization's cybersecurity posture, risk management, and overall business continuity. Here's how I would lead the conversation:

**Setting the Context**

Start by providing a brief overview of what a penetration test is and its purpose. Explain that a penetration test is a controlled and systematic simulation of a cyber attack on the company's systems, networks, and applications to identify vulnerabilities and assess the organization's ability to withstand real-world threats.

**Proactive Risk Management**

Emphasize that a penetration test is a proactive approach to risk management. By simulating real-world cyber threats, the organization can identify weaknesses in its defenses before malicious actors exploit them. This helps the company stay ahead of potential attacks and enhances its overall security posture.

**Identifying Vulnerabilities**

Highlight that one of the primary benefits of a penetration test is the identification of vulnerabilities within the company's infrastructure. The test will uncover potential weaknesses in applications, networks, and systems that could be exploited by attackers. This knowledge allows the company to prioritize and address these vulnerabilities before they can be maliciously exploited.

**Assessing Defenses**

Explain that a penetration test assesses the effectiveness of the company's existing security controls and incident response procedures. It helps determine how well the organization's defenses hold up against various attack scenarios, enabling the leadership to make informed decisions about security investments and improvements.

**Compliance and Regulatory Requirements**

Mention that penetration testing is often required for compliance with industry regulations and standards such as PCI DSS, HIPAA, GDPR, and others. Conducting regular penetration tests demonstrates the company's commitment to meeting regulatory requirements and safeguarding customer data.

**Business Continuity and Reputation Protection**

Stress that a successful cyber attack can have severe consequences for the company's reputation, customer trust, and financial stability. A penetration test helps minimize the risk of data breaches, downtime, and financial losses by identifying and addressing security gaps before they lead to actual incidents.

**Security Investment Justification**

Explain that a penetration test provides valuable data to justify security investments. By presenting the findings and potential impact of vulnerabilities, the leadership can make more informed decisions on allocating resources for security improvements and prioritize areas that need immediate attention.

**Empowering the Security Team**

Highlight that a penetration test empowers the internal security team by providing them with actionable insights and real-world experiences of how attackers might target the company. It helps the team understand potential weaknesses better and enhances their ability to respond effectively to future threats.

**Enhancing Trust with Customers and Partners**

Convey that conducting regular penetration tests can help build trust with customers and business partners. Demonstrating a commitment to security and a proactive approach to protecting sensitive data can positively impact business relationships.

**Continuous Improvement**

Emphasize that a penetration test is not a one-time event but part of a broader security strategy. Regular testing allows the organization to continuously improve its security measures, stay resilient against evolving threats, and foster a security-focused culture.

**Conclusion**

Summarize the benefits of a penetration test as a critical component of the organization's cybersecurity strategy. Emphasize that investing in proactive security measures, like penetration testing, is an essential step towards safeguarding the company's assets, reputation, and long-term success.