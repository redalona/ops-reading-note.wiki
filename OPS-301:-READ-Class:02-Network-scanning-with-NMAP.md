This topic matters because networks uses ports to get to the right destination they are sending and receiving signals from and mixing ports with another will not work properly.

Readings: Network scanning with NMAP
Below you will find reading material and additional resources that support today’s topic and the upcoming lecture.

Review the Submission Instructions for guidance on completing and submitting this assignment.

Reading
For Lecture & Lab
## [What is a Port Scanner and How Does it Work?](https://www.varonis.com/blog/port-scanning-techniques/)

1. **What is a port?**
- A port is a virtual location where networking communication starts and ends (in a nutshell). For a more in-depth explanation, we need to establish a little background information. 

2. **What does a port scanner send to a port to check the current status?**
- A port scanner sends a network request to connect to a specific TCP or UDP port on a computer and records the response.

3. **When a port scanner sends a request to connect, what are the three possible responses? Describe them.**
<br>The three types of responses are below:
- Open, Accepted: The computer responds and asks if there is anything it can do for you.
- Closed, Not Listening: The computer responds that “This port is currently in use and unavailable at this time.”
- Filtered, Dropped, Blocked: The computer doesn’t even bother to respond.
4. **What is the difference between TCP and UDP?**
- TCP and UDP are the two most common protocols in use for Internet Protocol (IP) networks. Transmission Control Protocol (TCP) is a nice orderly transaction protocol: TCP sends each packet in order, complete with error checking, verification, and a 3-way handshake to confirm each packet is successful.

- UDP doesn’t have any error checking but tends to be faster. Live streaming and online video games often use UDP for this reason. UDP is a connectionless protocol, so programs that use UDP just send the data – and if you miss a packet, you will never get it again.

## [Common Ports](https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/)<br>
List and describe the ports used for the following:<br><br>
**Telnet**: The telecommunication network protocol, or what we commonly call Telnet, communicates over TCP port 23.<br>
**SSH**: Secure Shell. This communicates over TCP port 22.<br>
**DNS**: Domain Name System. This DNS communication is commonly used to convert the name that you’re typing in to the IP address of the service. DNS are communicating over the UDP protocol using port 53.<br>
**SMTP**: The Simple Mail Transfer Protocol. This is server-to-server communication and it’s one of the most common ways to send email messages over the internet. If you’re communicating in the clear– or what we call plaintext– using SMTP, then you’re probably using TCP port 25. Most people will be using an encrypted form of SMTP that uses TLS. And that commonly uses TCP port 587. If you’ve ever configured one of your mobile devices to send outgoing email, then you’re probably configuring the SMTP settings on that device. For inbound email, you’re probably using one of two different email protocols, either IMAP or POP3. <br>
**[HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)**:Hypertext Transfer Protocol (HTTP) is an application-layer protocol for transmitting hypermedia documents, such as HTML. It was designed for communication between web browsers and web servers, but it can also be used for other purposes. HTTP follows a classical client-server model, with a client opening a connection to make a request, then waiting until it receives a response. HTTP is a stateless protocol, meaning that the server does not keep any data (state) between two requests.[The HTTP Server utilizes the same well-known TCP port 80 ](https://learn.microsoft.com/en-us/azure/rtos/netx-duo/netx-duo-web-http/chapter1). <br>
**HTTPS**: Hypertext Transfer Protocol Secure, communicating over TCP port 443. This encrypted communication historically used SSL, or Secure Sockets Layer, although newer web servers will use a newer version of SSL called TLS, or Transport Layer Security.<br>
**RDP**: Some type of remote access software to see the desktop of a remote computer. The Windows operating system uses Remote Desktop Protocol, or RDP, to provide that shared desktop view, and it commonly communicates using TCP port 3389.<br>
[Ping](https://www.colocationamerica.com/how-does-ping-work): Remember that a ping test uses ICMP, so there are no real ports being used. ICMP basically roofs, or sits on top of, the IP address. Therefore it is not a layer four protocol. That means that you don't have to worry about assigning ports to a ping test. This makes the test simple, fast, and effective. In other words—less random.<br>

## Things I want to know more about
What are the less common ports that are being used by big tech companies like google or any other social media platform?