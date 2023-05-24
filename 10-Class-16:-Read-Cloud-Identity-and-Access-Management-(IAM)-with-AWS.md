# **Introduction**
***

Identities are one of the most important security layers in modern organizations. Identities, and the accounts they are connected to, allow those organizations to control who has access to their systems and services; to identify the actions that users, systems, and services are performing; and to control the rights that those accounts have and don't have. All of that means that a well-designed identity and access management architecture and implementation is critical to how organizations work.

Identities are claimed through an authentication process that proves that the identity belongs to the user who is claiming it. That user is then authorized to perform actions based on the rights and privileges associated with their user account.

## **Identity**

Identities are the sets of claims made about a subject. Subjects are typically people, applications, devices, or organizations, but the most common application of identity is to individuals. Identities are typically linked to information about the subject, including details that are important to the use of their identity. This information includes attributes, or information about the subject. Attributes can include a broad range on information, from name, age, location, or job title, to physical attributes like hair and eye color or height.

> Attributes are sometimes differentiated from traits. When used this way, attibutes are changeable things, like the subject's title or address, whereas traits are inherent to the subject, such as height, eye color, or place of birth.

When a subject wants to use their identity, they need to use one of a number of common ways to assert or claim an identity:

* Usernames
* Certificates
* Tokens
* SSH keys
* Smartcards

## **Authentication and Authorization**

When a subject wants to claim an identity, they need to prove that the identity is theirs. That means they need to authenticate. Authentication technologies like authentication protocols, servers, and standards all serve to ensure that the subject is who they claim that they are, that the authentication process remains safe and secure, and that capabilities like the ability to use single sign-on (SSO) work.

Authorization verifies what you have access to. When combined, authentication and authorization first verify who you are, and then allow you to access resources, systems, or other objects based on what you are authorized to use.

## **Authentication and Authorization Technologies**

The Extensible Authentication Protocol (EAP) is an authentication framework that is commonly used for wireless networks. Many different implementations exist that use the EAP framework, including vendor-specific and open methods like EAP-TLS, LEAP, and EAP-TTLS.

Challenge Handshake Authentication Protocol (CHAP) is an authentication protocol designed to provide more security than protocols like PAP, which you will read about later. CHAP uses an encrypted challenge and three-way handshake to send credentials.

Microsoft introduced their own version of CHAP called MS-CHAP, but vulnerabilities in both MS-CHAP versions 1 and 2 have led to it being largely replaced by other protocols.

Password Authentication Protocol (PAP) is a password-centric authentication protocol that was commonly used with the Point-to-Point Protocol (PPP) to authenticate users.

> What's wrong with PAP? PAP sends unencrypted passwords, making it unsuitable for use in most modern networks.

802.1X is an IEEE standard for network access control (NAC), and it is used for authentication for devices that want to connect to a network. In 802.1X systems, supplicants send authentication requests to authenticators such as network switches, access points, or wireless controllers. Those controllers connect to an authentication server, typically via RADIUS. The RADIUS servers may then rely on a backend history using LDAP or Active Directory as a source of identity information.

RADIUS (Remote Authentication Dial-in User Service) is one of the most common authentication, authorization, and accounting (AAA) systems for network devices, wireless networks, and other services. RADIUS operate via TCP or UDP and operates in a client-server model. RADIUS sends passwords that are obfuscated by a shared secret and MD5 hash, meaning that its password security is not very strong. RADIUS traffic between the RADIUS network access server and the RADIUS server is typically encrypted using IPSec tunnels or other protections to protect the traffic.

> RADIUS is often associated with AAA systems. In an AAA system, users must first authenticate, typically with a username and password. The system then allows them to perform actions they are authorized to by policies or permissions settings. Accounting tracks resource utilization like time, bandwidth, or CPU utilization.

Terminal Access Controller Access Control System Plus (TABACS+), is a Cisco-designed extension to TABACS, the Terminal Access Controller Access Control System. TABACS+ uses TCP traffic to provide authentication, authorization, and accounting services. It provides full-packet encryption as well as granular command controls, allowing individual commands to be secured as needed.

Kerberos is designed to operate on untrusted networks and uses authentication to shield its authentication traffic. Kerberos users are composed of three main elements: the primary, which is the username; the instance, which helps to differentiate similar primaries; and realms, which consist of groups of users. Realms are typically separated by trust boundaries and have distinct Kerberos key distribution centers (KDCs).

When a client wants to use Kerberos to access a service, the client requests an authentication ticket, or ticket-granting ticket (TGT). An authentication server checks the client's credentials and responds with the TGT, which is encrypted using the ticket-granting service's (TGS) secret key. When the client wants to use a service, the client sends the TGT to the TGS (which is usually also the KDC) and includes the name of the resource it wants to use. The TGS sends back a valid session key for the service, and the client presents the key to the service to access it.

Internet-based system often rely on a number of core technologies to accomplish authentication and authorization. These include the following:

* Security Assertion Markup Language (SAML) is an XML-based open standard for exchanging authentication and authorization information
* OpenID is an open standard for decentralized authentication
* OAuth is an open standard for authorization used by many websites. OAuth provides a method for users to determine what information to provide to third-party applications and sites without sharing credentials

## **Single Sign-On**

Single Sign-On (SSO) systems allow a user to log in with a single identity and then use multiple systems or services without reauthenticating. SSO systems provide significant advantages because they simplify user interactions with authentication and authorization systems, but they require a trade-off in the number of identity-based security boundaries that are in place.

Single Sign-On is commonly implemented using LDAP and Kerberos such as Windows domains and Linux infrastructures, or via a SAML implementation for web applications and federated services.

## **Federation**

In many organizations, identity information is handled by an identity provider (IdP). Identity providers manage the life cycle of digital identities from creation through maintainance to eventual retirement of the identity in the systems and services it supports. Identity providers are often part of federated identity deployments, where they are paired with relying parties, which trust the identity provider to handle authentication and then rely on the authentication to grant access to services.

Here are some of terms commonly used in federated environments that you should be aware of:

* The principle, typically a user
* Identity providers (IdPs), who provide identity and authentication services via an attestation process in which the IdP validates that the user is who they claim to be
* Service providers (SPs), who provide services to users who identities have been attested to by an identity provider.

In addition, the term relying party (RP) is sometimes used, with a similar meaning to a service party. An RP will require authentication and identity claims from an IdP.

## **Directory Services**

Directory services are used in networks to provide information about systems, users, and other information about an organization. Directory services like the Lightweight Directory Access Protocol (LDAP) are commonly deployed as part of an identity management infrastructure and offer hierarchically organized information about the organization.

Since directories contain significant cant amounts of organizational data and may be used to support a range of services, including directory-based authentication, they must be well protected. The same set of needs often means that directory servers need to be publicly exposed to provide services to systems or business partners who need to acces the directory information.

## **Authentication Methods**

Once you've claimed an identity by providing a username or some other means, your next step is to prove that the identity belongs to you. That process is the core of the authentication process.

Using a password that remains the most common means of authentication, but passwords have a number of flaws. The first, and most important, is that passwords can be stolen and used by third-parties with relative ease. Unless the owner of the passwod changes it, the password will remain usable by attackers. Passwords are also susceptible to brute-force attacks, allowing a determined attacker who can spend enough time freely using them to eventually break into a system. This has led to the use of multiple factors, preventing a lost or stolen password from allowing easy account compromise.

## **Multifactor Authentication**

One way to ensure that a single compromised factor like a password does not create undue risk is to use multifactor authentication (MFA). Multifactor authentication is becoming broadly available and in fact is increasingly a default option for more security-conscious organizations.

There are three major type of factors:

* Something you know
* Something you have
* Something you are
* Somewhere you are
* Something you can do
* Something you exhibit
* Someone you know

As with all security technologies, it is only a matter of time until new attacks against multifactor authentication compromise our MFA systems.

## **One-time passwords**

A common implementation of a second factor is the use of one-time passwords. One-time passwords are an important way to combat password theft and other password-based attacks. As its name implies, a one-time password is usable only once. An attacker can obtain a one-time password but cannot continue using it, and it means that brute-force attacks will be constantly attempting to identify a constantly changing target.

There are two primary models for generation of one-time passwords. The first is time-based one-time passwords (TOTPs), which use an algorithm to derive a one-time password using the current time as part of the code-generation process. Authentication applications like Google Authenticator use TOTP. The code is valid for a set period of time and then moves on to the next time-based code, meaning that even if a code is compromised it will be valid for only a relatively short period of time.

The another one-time password generation model is HMAC-based one-time password (HOTP). HMAC stands for hash-based message authentication codes. HOTP uses a seed value that both the token or HOTP code-generation application and the validation server use, as well as a moving factor. 

In addition to application and hardware tokens, a third common implementation of a one-time password system is the use of codes based on the short message service (SMS), or text message. In this model, when a user attempts to authenticate, an SMS message is sent to their phone, and they then input that code as an additional factor for the authentication process.

In situations where hardware and software tokens as well as SMS aren't suitable, some organizations will implement a phone call - based push notification. Push notification are messages sent to a user to inform them of an event, in this case an authentication attempt. If users respond to the phone call with the requested validation, typically by pushing a specific button on the keypad - the authentication can proceed.

Although one-time passwords that are dynamically generated as they are needed are more common, at times there is a need for a one-time password that does not require device or connectivity. In those cases, static codes remain a useful option. Static codes are also algorithmically generated like other one-time passwords but are pre-generated and often printed or stored in a secure location. This creates a new risk model, which is that the paper they are printed on could be stolen, or if they are stored electronically the file they're stored in could be loss or accessed. This would be equivalent to losing a button-press activated token or an unlocked smatphone, so static codes can be dangerous if they are not properly secured.

## **Biometrics**

Biometric factors are an example of the "something you are" factor, and they rely on the unique physiology of the user to validate their identity.

* Fingerprints
* Retina scanning
* Iris recognition
* Facial recognition
* Voice recognition
* Vein recognition
* Gait analysis

Biometric technologies are assessed based on four major measures. The first is Type I errors, or false rejection rate (FRR). False rejection errors mean that a legitimate biometric measure was presented and the system rejected it. Type II errors, or false acceptance errors, are measured as the false acceptance rate (FAR). These occur when a biometric factor is presented and is accepted when it shouldn't be. These are compared using a measure called the relative operating characteristic (ROC). The ROC compares the FRR against the FAR of the system. For most system, as you decrease the likelihood of false rejection, you will increase the rate of false acceptance, and determining where the accuracy of a system should be set to minimize false acceptance and prevent false rejection is an important element in the configuration of biometric systems.

The place on the chart where FAR and FRR cross over is called the crossover error rate.

## **Knowledge-Based Authentication**

KBA is frequently used for password resets in the form of security questions. In any KBA implementation, it is important that others cannot easily discover the answer, that the answer is unique, and that the answer is something that the user should be able to remember easily or will likely know. Allowing users to set their own questions or asking about more obscure information is a more secure option.

## **Managing Authentication**

For individuals, one option that provides a high level of security is a password key (often called a security key). These are hardware devices that support things like one-time password, public key cryptography for security certificates, and various security protocols like FIDO and Universal 2nd Factor (U2F).

Password vaults (often called password managers) are another common solution for authentication management. They are software solutions that store, manage, and secure passwords and other information, allowing users to use strong passwords without memorizing dozens, or even hundreds, of individual complex passwords. Enterprise password manager applications are widely deployed in organizations to help with management of servers, applications, and devices, and they have additional features like logging and auditing as well as management tools to ensure that passwords are properly rotated and monitored for use and abuse.

Computers also have the ability to have built in or add-on security modules like the Trusted Platform Module (TPM) standard. TPM modules or chips have a built-in cryptoprocessor used to store RSA key pairs protected by a password set by the system owner. TPM modules can help prevent unauthorized changes to firmware and software as part of a trusted or secure boot process, and they are supported by operating systems allowing drive encryption and other cryptographic-based security features.

Hardware security modules (HSMs), which are most often found as either an independent physical device or a plug-in expansion card for a computer, integrate cryptoprocessors to securely create, store, and manage encryption jeys; provide encryption and decryption services; and perform cryptogaphic processing in a secure way. Cloud providers now provide HSMs as a service, allowing a secure way to add HSMs to cloud infrastructure.

## **Accounts**

Claiming an identity and being authorized to access a system or service requires an account. Accounts contain the information about a user, including things like rights and permissions that are associated with the account.

### **Account Types**

* User accounts
* Privileged or administrative accounts
* Shared and generic accounts or credentials
* Guest accounts
* Service accounts

### **Account Policies and Controls**

Account policies are set to provide controls about how and when accounts can be used, to control password complexity, lifespan, and other details.

In addition to controls related to passwords, account controls can leverage other information from the login process. Common controls include the following:

* The time of day, which can prevent employees from accessing systems after their shift, potentially reducing the opportunities for attackers to use the accounts when the account owner won't notice or for insiders to abuse their privileges. Time-based logins are more common for shift-based or hourly workers.
* The network location of the system that is being authenticated to.
* Geotagging is also sometimes used with this to tag specific data or systems with locations they can be used in.

### **Privilege Access Management (PAM)**

Privilege access management (PAM) tools can be used to handle the administrative and privileged accounts you read about earlier in this section. PAM tools focus on ensuring that the concept of leat privilege is maintained by helping administrators specify only the minimum set of privileges needed for a role or task. PAM tools often provide more detailed, granular controls; increased audit capabilities; and additional visibility and reporting on the state of privileged accounts.

## **Access Control Schemes**

User accounts and account controls are important, but system also implement access controls schemes to determine which users, services, and programs can access various files or other objects that they host.

Attribute-based access control (ABAC) relies on policies that are driven by attributes of the users. This allows for complex rulesets based on combinations of attibutes that provide users with specific rights that match the attributes they have. The downside of ABAC policies is that they can also be complex to manage well due to their flexibility.

Role-based access control (RBAC) systems rely on roles that are then matched with privileges that are assigned to those roles. This makes RBAC a popular option for enterprises that can quickly categorize employees with the roles like "cashier" or "database administrator" and provide users with the appropriate access to systems and data based on those roles. RBAC systems boil down to three primary rules:

* Role assignment
* Role authorization
* Permission authorization

Rule-based access control, also sometimes called RBAC (and RuRBAC to help differentiate it from role-based access control) is applied using a set of rules, or access control lists (ACLs), that apply to various objects or resources.

Mandatory access control (MAC) systems rely on the operating system to enforce control as set by a security policy administrator.

Discretionary access control (DAC) is an access control scheme that many people are used to from their own home Pcs. The owner of a file (or directory) can set permissions that apply to the owner, the group, or the world, and they can choose to allow the file to be read, modified, or executed.

Privileged access management is a set of controls, tools, and processes used to handle privileges for elevated accounts and rights.

* Conditional access describes the process of testing the security state of devices and users before allowing access to data, networks, or other resources. The advantage of conditional access is that it does not simply look for permissions to provide access control. Instead, you need to have both permissions or rights to access an object and a system or device that is sufficiently secure or trusted to access the object as well.

### **Filesystem Permissions**

Filesystem controls determine which accounts, users, groups, or services can perform actions like reading, writing, and executing (runnning) files.

# **Questions**
***

[Source](https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf)

## **1. What were the three commands used for the attack?**

## **2. What misconfiguration of AWS components allowed the attacker to access sensitive data?**

## **3. What are two of the AWS Governance practices that could have prevented such attack?**