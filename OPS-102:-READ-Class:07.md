# Readings: Network Connectivity
*Below you will find some reading materials and videos that support today’s topic and the upcoming lecture.*

Reading
[SSH Protocol](https://www.ssh.com/ssh/protocol/)

## What is the Secure Shell (SSH) Protocol?
- The *SSH protocol* (also referred to as Secure Shell) is a method for secure remote login from one computer to another. It provides several alternative options for strong authentication, and it protects communications security and integrity with strong encryption. It is a secure alternative to the non-protected login protocols (such as [telnet](https://www.ssh.com/ssh/telnet), rlogin) and insecure file transfer methods (such as [FTP](https://www.ssh.com/ssh/ftp/)).
## What are the typical uses of the SSH protocol?
The protocol is used in corporate networks for:

- providing secure access for users and automated processes

- interactive and automated file transfers

- issuing remote commands

- managing network infrastructure and other mission-critical system components.

## How does the SSH protocol work?
- The protocol works in the client-server model, which means that the connection is established by the SSH client connecting to the SSH server. The SSH client drives the connection setup process and uses public key cryptography to verify the identity of the SSH server. After the setup phase the SSH protocol uses strong symmetric encryption and hashing algorithms to ensure the privacy and integrity of the data that is exchanged between the client and server.
## How is the data kept safe when transmitted between the SSH client and server?
- *SSH provides strong encryption and integrity protection*

Once a connection has been established between the SSH client and server, the data that is transmitted is encrypted according to the parameters negotiated in the setup. During the negotiation the client and server agree on the symmetric encryption algorithm to be used and generate the encryption key that will be used. The traffic between the communicating parties is protected with industry standard strong encryption algorithms (such as AES (Advanced Encryption Standard)), and the SSH protocol also includes a mechanism that ensures the integrity of the transmitted data by using standard hash algorithms (such as SHA-2 (Standard Hashing Algorithm)).

## What is SFTP?
- SFTP (SSH File Transfer Protocol) is a secure file transfer protocol. It runs over the [SSH protocol](https://www.ssh.com/ssh/protocol). It supports the full security and authentication functionality of SSH.

# [What is RDP? And how to use it](https://www.comparitech.com/net-admin/what-is-rdp/)


## What is Windows Remote Desktop Connection?
- The Windows Remote Desktop Connection tool gives users the ability to connect to a remote Windows PC or server over the internet or on a local network, giving them full access to the tools and software installed on it. This is made possible by Microsoft’s own Remote Desktop Protocol (or RDP for short).
## What is RDP?
- The Remote Desktop Protocol allows remote users to see and use Windows on a device in another location. Key peripherals like your keyboard and mouse are shared with the remote machine, allowing you to use and control it as if you were sat right in front of it.


## What is the RDP port number?
- The Remote Desktop Protocol (RDP) operates over TCP port 3389.