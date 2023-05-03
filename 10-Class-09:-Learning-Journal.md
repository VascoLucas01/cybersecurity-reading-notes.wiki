# **Introduction**
***

[Date: 2023/05/03]

In this Class 09: Learning Journal, I am going to talk about the main ideas/concepts covered in the public key infrasstructure lecture.

# **Today I Learned**
***

## **Encoding**

* Encoding is the process of putting a sequence of characters into a specialized format
* Decoding is the process of converting an encoded format back into the original sequence of characters

## **Asymmetric Key Cryptography**

Public key cryptography

Public key infrastructure (PKI):

* Certificates
* HTTPS
* Pretty Good Privacy (PGP)

## **Symmetric Encryption**

* Same secret key is used for ecnryption and decryption
* Fast - suitable for bulk encryption of large amount of data
* Problem storing and distributing key securely
* Confidentiality only - sender and recipient know the same key

## **Symmetric Algorithms**

Modern, secure symmetric algorithms:

* AES (Advanced Encryption Standard, also known as Rijndael) is the most popular and widely used symmetric encryption algorithm

Insecure symmetric algorithms:

* DES 56-bit key size, practically broken, can be brute-forced
* 3DES (Triple DES) 64-bit cipher, considered broken
* RC2 64-bit cipher, considered broken
* RC4 stream cipher, broken, practical attacks demonstrated
* Blowfish old 64-bit cipher, broken, practical attacks demonstrated
* GOST Russian 64-bit block cipher, disputable security, considered risky

## **Asymmetric Encryption**

Public/private key pair:

* If the public key encrypts, only the private key can decrypt
* If the private key encrypts, only the public key encrypts
* Private key cannot be derived from the public key
* Private key must be kept secret
* Public key is easy to distribute (anyone can have it)

Message size is limited to key size so not suitable for large.

Used for small amounts of authentication data.

## **Asymmetric Algorithms**

Asymmetric key cryptosystems provide:

* Key-pair generation
* Encryption algorithms
* Digital signature algorithms
* Key exchange algorithms

In public key cryptosystems, a message encrypted by the public key is later decrypted by the private key.

## **Public Key Cryptography Algorithms**


# **Reflection**
***