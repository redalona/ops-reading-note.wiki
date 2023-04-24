This topic is important since data can be sensitivity and may result in huge loss in a company or organization that is why using file encryption is necessary when sharing files that contains sensitive data.
Readings: 
# Data file encryption

Below you will find reading materials and additional resources that support today’s topic and the upcoming lecture.

Review the Submission Instructions for guidance on completing and submitting this assignment.
Reading

## [Applying The CIA Triad To Your Enterprise File Transfer](https://www.jscape.com/blog/implementing-the-cia-triad-when-transferring-files-through-the-internet)

## [What Are MD5, SHA-1, and SHA-256 Hashes, and How Do I Check Them?](https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/)

1. You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?
- Since our topic is about Data file encryption, Using Encryption or Hashing for confidentiality and making sure this encrypted/hashed files are only given to people who are responsible for the files in the file server and making sure these people acknowledge that they have received these files through encryption/hashing and using MFA and Signatures for authentication.
2. Explain how hashing verifies data integrity using non-technical terms.
- Hashing is an operation that takes any string of text, regardless of length or size, as input and then provides a fixed-length string of characters as output.<p>a. The lengths of the equivalent hashes in the examples are exactly the same (in this case 32 characters long), regardless of the lengths of their original text. This behavior should hold true even if the original text is a single word or a 1,000-page document.</p><p>b. Even a slight difference in the original text ("the quick" vs "the quikk") results in two different hashes.
3. How is hashing and encryption different?
- A hash looks pretty much like the output of an encryption operation (a.k.a. ciphertext) does it? Well, encryption and hashing operations do have similarities. However, they also have a couple of differences. First of all, unlike encryption, hashing is always one way. In fact, hashing is often called "one way encryption". So, while you can decrypt an encrypted text, you cannot "de-hash" a hashed text. We'll see why this can be a useful feature when we explain how hashes are used, e.g. in password authentication systems.