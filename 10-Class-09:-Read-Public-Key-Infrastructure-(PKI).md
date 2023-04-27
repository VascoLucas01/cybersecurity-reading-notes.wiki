# **Introduction**
***

The major strength of public key encryption is its ability to facilitate communication between parties previouly unkwown to each other. This is made pissible by the public key infrastructure (PKI) hierarchy of trust relationships. These trusts permit combining asymmetric cryptography with symmetric cryptography along with hashing and digital certificates, giving us a hybrid cryptography.

# **Certificates**

Digital certificates provide communicating parties with the assurance that the people they are communicating with truly are who they claim to be. Digital certificates are essentially endorsed copies of an individual's public key. When users verify that a certificate was signed by a trsuted certificate authority (CA), they know that the public key is legitimate.

Digital certificates contain specific identifying information, and their construction is governed by an international standard - X.509. Certificates that conform to X.509 contain the following attributes:

* Version of X.509 to which the certificate conforms
* Serial number (from the certificate creator)
* Signature algorithm  identifier (specifies the technique used by the certificate authority to digitally sign the contents of the certificate)
* Issuer name (identification of the certificate authority that issued the certificate)
* Validity period (specifies the dates and times - a starting data and time and an expiration data and time - during which the certificate is valid)
* Subject's Common Name (CN) that clearly describes the certificate owner (e.g., "certmike.com")
* Certificates may optionally contain Subject Alternative Names (SAN) that allow you to specify additional items (IP addresses, domain names, and so on) to be protected by the single certificate
* Subject's public key (the meat of the certificate - the actual public key the certificate owner used to set up secure communications)

The current version of X.509 (version 3) supports certificate extensions - customized variables containing data inserted into the certificate by the certificate authority to support tracking of certificates or various applications.

Certificates may be issued for a variety of purposes. These include providing assurance for the public keys of 

* Computers/machines
* Individual users
* Email addresses
* Developers (code-signing certificates)

The subject of a certificate may include a wildcard in the certificate name, indicating that the certificate is good for subdomains as well. The wildcard is designated by an asterisk character.

> Wildcards are only good for one level of subdomain.


# **Certificate Authorities**
***

Certificate authorities (CAs) are the glue that binds the public key infrastructure together. These neutral organizations offer notarization services for digital certificates. To obtain a digital certificate from a reputable CA, you must prove your identity to the satisfaction of the CA. the following list includes some of the major CAs who provide widely accepted digital certificates:

* Symantec
* IdenTrust
* Amazon Web Services
* GlobalSign
* Comodo
* Certum
* GoDaddy
* DigiCert
* Secom
* Entrust
* Actalis
* Trustwave

If you don't recognize and trust the name of the CA that issued the certificate, you shouldn't place any trust in the certificate at all. PKI relies on a hierarchy of trust relationships. If you configure your browser to trust a CA, it will automatically trust all of the digital certificates issued by that CA. Browser developers preconfigure browsers to trust the major CAs to avoid placing burden on users.

Registration authorities (RAs) assist CAs with the burden of verifying users' identities prior issuing digital certificates. They do not directly issue certificates themselves, but they play an importante role in the certification process, allowing CAs to remotely validate user identities.

Certificate authorities must carefully protect their own private keys to preserve their trust relationships. To do this they often use an offline CA to protect their root certificate, the top-level certificate for their entire PKI. This offline CA is disconnected from networks and powered down until it is needed. The offline CA uses the root certificate to create subordinate intermediate CAs that serve as the online CAs used to issue certificates on a routine basis.

In the CA trust model, the use of a series of intermediate CAs is known as certificate chaining. To validate a certificate, the browser verifies the identity of the intermediate CA(s) first and then traces the path of trust back to a known root CA, verifying the identity of each link in the chain of trust.

Certificate authorities do not need to be third-party service providers. Many organizations operate internal CAs that provide self-signed certificates for use inside an organization. These certificates won't be trusted by the browsers of external users, but internal systems may be configured to trust the internal CA, saving the expense of obtaining certificates from a third-party CA.

# **Certificate Generation and Destruction**
***

The technical concepts behind the public key infrastructure are relatively simple. In the following sections, we'll cover the processes used by certificate authorities to create, validate, and revoke cliente certificates.

## **Enrollment**

When you want to obtain a digital certificate, you must first prove your identity to the CA in some manner; this process is called enrollment. As mentioned previouly, this sometimes involves physically appearing before an agent of the certification authority with the appropriate identification documents. Some certificate authorities provide other means of verification, including the use of credit report data and identity verification by trusted community leaders.

Once you've satisfied the certificate authority regarding your identity, you provide them with your public key in the form of a Certificate Signing Request (CSR). The CA next creates an X.509 digital certificate containing your identifying information and a copy of your public key. The CA then digitally signs the certificate using the CA's private key and provides you with a copy of your signed digital certificate. You may then safely distribute this certificate to anyone with whom you want to communicate securely.

Certificate authorities issue different types of certificates depending upon the level of identity verification that they perform. The simplest, and most common, certificates are Domain Validation (DV) certificates, where the CA simply verifies that the certificate subject has control of the domain name. Extended Validation (EV) certificates provide a higher level of assurance and the CA takes steps to verify that the certificate owner is a legitimate business before issuing the certificate.

### **Verification**

When you receive a digital certificate from someone with whom you want to communicate, you verify the certificate by checking the CA's digital signature using the CA's public key. Next, you must check and ensure that the certificate was not revoked using a certificate revocation list (CRL) or the Online Certificate Status Protocol (OCSP). At this point, you may assume that the public key listed in the certificate is authentic, provided that it satisfies the following requirements:

* The digital signature is authentic
* You trust the CA
* The certificate is not listed on a CRL
* The certificate actually contains the data you are trusting

The last point is a subtle but extremely important item. Before you trust an identifying piece of information about someone, be sure it is actually contained within the certificate.

> **Certificate pinning** approaches instruct browsers to attach a certificate to a subject for an extended period of time. When sites use certificate pinning, the browser associates that site with their public key. This allows users or administrators to notice and intervene if a certificate unexpectedly changes.

### **Revocation**

Occasionally, a certificate authority needs to revoke a certificate. This might occur for one of the following reasons:

* The certificate was compromised (for example, the certificate owner accidentally gave away the private key)
* The certificate was erroneously issued (for example, the CA mistakenly issues a certificate without proper verification)
* The details of the certificate changed (for example, the subject's name chnged)
* The security association changed (for example, the subject is no longer employed by the organization sponsoring the certificate)

> The revocation request grace period is the maximum response time within which a CA will perform any requested revocation. This is defined in the certificate practice statement (CPS). The CPS states the practices a CA employs when issuing or managing certificates.

You can use three techniques to verify the authenticity of certificates and identify revoked certificates:

**Certificate Revocation Lists (CRL)** are maintained by the various certificate authorities and contain the serial numbers of certificates that have been issued by a CA and have been revoked along with the date and time the revocation went into effect.

**Online Certificate Status Protocol (OCSP).** This protocol eliminates the latency inherent in the use of certificate revocation lists by providing a means for real-time certificate verification. When a client receives a certificate, it sends an OCSP request to the CA's OCSP server. The server then responds with a status of valid, invalid, or unknown. The browser uses this information to determine whether the certificate is valid.

**Certificate Stapling.** The primary issue with OCSP is that it places a significant burden on the OCSP servers operated by certificate authorities. These servers must process requests from every single visitor to a website or other user of a digital certificate, verifying that the certificate is valid and not revoked.

It is an extension to the Online Certificate Status Protocol that relieves some of the burden placed upon certificate authorities by the original protocol.

### **Certificate Formats**

Digital certificates are stored in files, and those files come in a variety of different formats, both binary and text-based:

* The most common binary format is the Distinguished Encoding Rules (DER) format. DER certificates are normally stored in files with the .DER, .CRT, or .CER extensions.
* The Privacy Enhanced Mail (PEM) certificate format is an ASCII text version of the DER format. PEM certificates are normally stored in files with the .PEM or .CRT extensions.
* The Personal Information Exchange (PFX) format is commonly used by Windows systems. PFX certificates may be stored in binary form, either .PFX or .P12 file extensions.
* Windows systems also use P7B certificates, which are stored in ASCII text format.

# **Questions**
***

## **1. Name the three main components which make up PKI.**

The three main components which make up PKI are:

* Entities
* Certificate Authorities (CAs)
* Certificates

## **2. How would you explain, to a non-technical friend, the role PKI plays in protecting traffic between your browser and a web server.**

PKI is like a secret handshake between your browser and a web server that helps them trust each other. When you visit a website with https in the address, your browser checks to see if the website has a certificate that proves it's really the website it claims to be. If it does, your browser and the website use that certificate to encrypt all the information that's sent between them, so nobody else can see it. It's like they're speaking in a secret code that only they can understand, and nobody else can eavesdrop on their conversation. That's how PKI helps keep your online activity safe and secure.

## **3. What is the main weakness of the PKI architecture?**

The main weakness of the PKI architecture is that any Certificate Authority can issue a certificate for any person or computer. This means that if a certificate authority is compromised or coerced, it could issue fraudulent certificates to malicious parties who could use them to conduct man-in-the-middle attacks or other forms of cybercrime. This limits the trust that can be placed on certificates from public Certificate Authorities.

