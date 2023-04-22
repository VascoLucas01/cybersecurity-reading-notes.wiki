# **Introduction**
***

Cryptography is the practice of encoding information in a manner that it cannot be decoded without access to the required decryption key. Cryptography consists of two main operations:

* **Encryption.** Transforms plain-text information into ciphertext using an encryption key
* **Decryption.** Transforms ciphertext back into plaintext using a decryption key

Cryptography has several important goals. First among these is the goal of confidentiality, which corresponds to one of the three legs of the CIA triad. Organizations use encryption to protect sensitive information from prying eyes. The second goal, integrity, also corresponds to one of the three elements of the CIA triad. Organizations use cryptography to ensure that data is not maliciously or unintentionally altered. When we get to the third goal, authentication, the goals of cryptography begin to differ from the CIA triad. Although authentication begins with the letter A, remember that the A in the CIA triad is "availability". Authentication referes to uses of encryption to validate the identity of individuals. The fourth goal, nonrepudiation, ensures that individuals can prove to a third party that a message came from its purported sender.

# **Historical Cryptography**
***

Historical methods of cryptography predate predate the modern computer age. These methods did not depend on mathematics, as many modern methods do, but rather on some technique for scrambling the text.

* A cipher is a method used to scramble or obfuscate chararcters to hide their value.
* Ciphering is the process of using a cipher to do that type of scrambling to a message.

The two primary types of nonmathematical cryptography, or ciphering methods, are substitution and transposition.

# **Substituion Ciphers**
***

A substitution cipher is a type of coding of ciphering system that changes one character or symbol into another. 

For more information, see the method used in one of the oldest known substitution ciphers called the [Caesar cipher](https://en.wikipedia.org/wiki/Caesar_cipher).

Additionally, ROT13, or "rotate 13", is another simple substsitution cipher. The ROT13 cipher works the same way as the Caesar cipher but rotates every letter 13 places in the alphabet.

# **Polyalphabetic Substitution**
***

One of the problems with substitution ciphers is that they did not change the underlying letter and word frequency of the text. One way to combat this was to have multiple substitution alphabets for the same message. Ciphers using this approach are known as polyalphabetic substitution ciphers. For example, you might shift the first letter by three to the right, the second letter by two to the right, and the third letter by one to the left; then repeat this formula with the next three letters.

For more information, see a most famous example of a polyalphabetic substitution from historical times called [Vigenere cipher](https://en.wikipedia.org/wiki/Vigen%C3%A8re_cipher).

# **Transposition Ciphers**
***

A transposition cipher involves transposing or scrambling the letters in a certain manner. Typically, a message is broken into block of equal size, and each block is then scrambled.

[Columnar transposition](https://www.geeksforgeeks.org/columnar-transposition-cipher/) is a classic example of a transposition cipher.

# **The Enigma Machine**
***

No discussion of the history of cryptography would be complete without discussing the Enigma machine. The Enigma machine was created by the German government during World War II to provide secure communication between military and political units.

The operator was responsible for configuring the machine to use the code of the day by setting the rotary dials at the top of the machine and configuring the wires on the front of the machine. The ineer workings of the machine implemented a polyalphabetic substitution, changing the substitution for each character of the message.

# **Steganography**
***

Steganography is the art of using cryptography techniques to embed secret messages within another file. Steganographic algorithms works by making alterations to the least significant bits of the many bits that make up image files. This technique allows communicating parties to hide messages in plain sight.

Steganographers often embed their secret messages within images, video files, or audio files because these files are often so large that the secret key would be easily missed by even the most observant inspector.

Adding digital watermarks to documents to protect intellectual property is accomplished by means of steganography. The hidden information is known only to the file's creator. If someone later creates an unauthorized copy of the content, the water mark can be used to detect the copy and trace the offending copy back to the source.

# **Goals of Cryptography**
***

Security practitioners use cryptographic systems to meet four fundamental goals: confidentiality, integrity, authentication and nonrepudiation.

## **Confidentiality**

Confidentiality ensures that data remains private in three different situations: when it is at rest, when it is in transit, and when it is in use.

Confidentiality is perhaps the most widely cited goal of cryptosystems - the preservation of secrecy for stored information or for communications between individuals or groups. Two main types of cryptosystems enforce confidentiality.

* **Symmetric cryptosystems.** It uses a shared key available to all users of the cryptosystem
* **Asymmetric cryptosystems.** It uses individual combinations of public and private keys for each user of the system.

> **NOTE:** Data in transit is also commonly called data on the wire, referring to the network cables that carry data communications.

When developing a cryptographic system for the purpose of providing confidentiality, you must think about three types of data:

* **Data at rest**, or stored data, is that which resides in a permanent location awaiting access. Examples of data at rest include data stored on hard drives, backup tapes, cloud storage services, USB devices, and other storage media.
* **Data in motion**, or data on the wire, is data being transmitted across a network between two systems. Data in motion might be traveling on a corporate network, a wireless network, or the public Internet.
* **Data in use** is data that is stored in the active memory of a computer system where it may be accessed by a process running on that system.

Data in motion may be susceptible to eavesdropping attacks, whereas data at rest is more susceptible to the theft of physical devices. Data in use may be accessed by unauthorized processes if the operating system does not properly implement process isolation.

Obfuscation is a concept closely related to confidentiality. It is the practice of making it intentionally difficult for humans to understand how code works. This technique is often used to hide the inner workings of software, particularly when it contains sensitive intellectual property. 

## **Integrity**

Integrity ensures that data is not altered without authorization. Integrity checks can ensure that stored data was not altered betwwen the time it was created and the time it was accessed. Integrity controls protect against all forms of alteration, including intentional alteration by a third party attempting to insert false information, intentional deletion of portions of the data, and unintentional alteration by faults in the transmission process.

Message integrity is enforced through the use of encrypted message digests, known as digital signatures, created upon transmission of a message. The recipient of the message simply verifies that the message's digital signature is valid, ensuring that the message was not altered in transit. Integrity can be enforced by both public and secret key cryptosystems.

## **Authentication**

Authentication verifies the claimed identity of system users and is major function of cryptosystems.

## **Nonrepudiation**

Nonrepudiation provides assurance to the recipient that the message was originated by the sender and not someone masquerading as the sender. Secret key, or symmetric key, cryptosystems do not provide this guarantee of nonrepudiation.

# **Cryptographic Concepts**

Before a message is put into a coded form, it is known as a plaintext message and is represented by the letter P when encryption functions are described. The sender of a message uses cryptographic algorithm to encrypt the plaintext message and produce a ciphertext message, represented by C. The recipient then uses a predetermined algorithm to decrypt the ciphertext message and retrieve the plaintext version.

## **Cryptographic Keys**

All cryptographic algorithms rely on keys to maintain their security. Every algorithm has a specific key space. The key space is the range of values that are valid for use as a key for a specific algorithm. A key space is defined by its key length. Key length is nothing more than the number is «««os binary bits in the key. The key space is the range between the key that has all 0s and the key that has all 1s.

> The Kerchoff principle is that a cryptographic system should be secure even if everything about the system, except the key, is public knowledge. Kerchoff's adherents retort that the opposite approach includes the dubious practice of "security through obscurity" and believe that publci exposure produces more activity and exposes more weaknesses more readily, leading to the abandonment of insufficiently strong algorithms and quicker adoption of suitable ones.



 
