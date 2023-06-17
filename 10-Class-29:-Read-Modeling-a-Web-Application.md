# **Introduction**

Threat modeling is an essential practice in cybersecurity that involves identifying and assessing potential threats and vulnerabilities in a system or network. It is like creating a map of potential dangers and weaknesses that could be exploited by malicious actors. By conducting a thorough threat modeling process, security professionals can gain a comprehensive understanding of the system's architecture, potential attack vectors, and the potential impact of various threats. This enables them to develop proactive strategies and countermeasures to mitigate risks and enhance the overall security posture. Threat modeling helps organizations prioritize their security efforts, allocate resources effectively, and build robust defenses against potential threats, ensuring a more resilient and secure environment.

The following text is based on two different articles:

* [Threat Modeling - OWASP](https://owasp.org/www-community/Threat_Modeling)
* [A Beginners Guide to the STRIDE Security Threat Model](https://www.ockam.io/blog/introduction_to_STRIDE_security_model)

# **Threat Modeling - OWASP**

The article discusses the concept of threat modeling and its importance in understanding and mitigating threats within the context of protecting something valuable. Threat modeling involves creating a structured representation of the information that affects the security of an application, system, network, or business process. It can be applied to various things such as software, applications, IoT devices, and more. A typical threat model includes a description of the subject being modeled, assumptions, potential threats, mitigations for each threat, and validation of the model. The process of threat modeling helps in capturing, organizing, and analyzing information to make informed decisions about application security risks. It also results in a prioritized list of security improvements. 

The article mentions the Threat Modeling Manifesto, which contains values, principles, patterns, and anti-patterns to guide practitioners in adopting and improving threat modeling practices. The objectives of threat modeling include identifying and assessing threats and vulnerabilities, and defining countermeasures to prevent or mitigate their impact. 

The article emphasizes that threat modeling should be conducted continuously throughout the software development lifecycle, with high-level models defined early on and refined as more details are added. Updating threat models is recommended after significant events or changes. The article presents a four-question framework for organizing threat modeling, which includes understanding the project, identifying potential threats, determining countermeasures, and evaluating the effectiveness of the process. A structured threat modeling process is described, and the benefits of threat modeling include providing a rational basis for security decisions and creating an assurance argument to justify the security of an application.

# **A Beginners Guide to the STRIDE Security Threat Model**

The article discusses the importance of threat modeling in building secure software and provides an overview of the STRIDE framework, which helps identify potential security threats. The STRIDE framework focuses on six areas: 

* Spoofing
* Tampering
* Repudiation
* Information Disclosure
* Denial of Service
* Elevation of Privilege

Spoofing refers to the act of impersonating someone or something in order to gain unauthorized access. It is crucial to authenticate requests and establish trust in the identity of the parties involved. Authentication methods such as API keys, access tokens, and signatures are discussed, along with their vulnerabilities to spoofing attacks.

Tampering refers to unauthorized alteration or modification of data. It is important to ensure the reliability and integrity of data by implementing measures like firewalls, partitioned storage, and log files for detecting tampering attempts.

Repudiation involves the ability to trace and connect security events to their source. By implementing auditing mechanisms, suspicious activities can be tracked, and accountability can be established. Tampered logs and spoofed accounts can undermine repudiation efforts.

Information Disclosure refers to the exposure of private or sensitive data. Breaches of this nature can have severe consequences, including financial losses and reputational damage. The article highlights common causes of information disclosure, such as insecure backups, buggy code, and buffer overflow attacks.

Denial of Service (DoS) attacks render a system unreachable or unusable by exploiting its resources. Storage and processing capabilities are areas of concern when considering DoS threats. The impact of a DoS attack can be exacerbated when combined with other security vulnerabilities.

Elevation of Privilege involves an attacker gaining unauthorized access with expanded privileges. This allows the attacker to perform actions beyond their usual role, potentially leading to tampering, repudiation, information disclosure, and even facilitating a denial of service. The lack of an audit trail can further complicate the detection of such attacks.

By understanding these six areas of the STRIDE framework, developers can proactively identify and mitigate potential security threats throughout the software development lifecycle.

# **Questions**

## **1. Explain threat modeling using real-world non-technical examples.**

Threat modeling can be understood using real-world non-technical examples by applying the concept to everyday scenarios. For instance, let's consider threat modeling in the context of securing a physical building. In this case, the threat model would involve identifying potential threats, such as unauthorized access, theft, or vandalism. The mitigation actions could include installing security cameras, implementing access control measures like key cards or biometric systems, and having security personnel on-site. By analyzing and addressing these threats, we can ensure the safety and security of the building.

## **2. What are the four questions that can help us organize threat modeling?**

* What are we working on?
* What can go wrong?
* What are we going to do about it?
* Did we do a good job?

## **3. You are the project lead for a new application. How would you explain the benefits of Threat Modeling to the rest of the team?**

* **Improved Security:** Threat modeling helps identify potential security risks and vulnerabilities early in the development process. By proactively addressing these threats, the team can build a more secure application that is less susceptible to attacks and data breaches.

* **Cost and Time Savings:** By identifying and addressing security issues at the design stage, the team can avoid costly and time-consuming rework later in the development lifecycle. Fixing security vulnerabilities after the application is deployed can be significantly more expensive and disruptive.

* **Enhanced Decision-Making:** Threat modeling provides a structured approach for analyzing risks and making informed decisions about security measures. It enables the team to prioritize security efforts based on the identified threats, ensuring that resources are allocated effectively.

* **Compliance and Trust:** By incorporating threat modeling into the development process, the team demonstrates a commitment to security and compliance requirements. This instills trust in customers, stakeholders, and regulatory bodies, enhancing the reputation of the application and the organization.

* **Continuous Improvement:** Threat modeling is an iterative process that encourages ongoing evaluation and improvement of security measures. By regularly reassessing the threat landscape and adapting the application's security controls, the team can stay ahead of emerging threats and evolving attack techniques.