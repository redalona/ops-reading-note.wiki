Readings: 
# RADIUS Authentication
Below you will find reading material and additional resources that support today’s topic and the upcoming lecture.

Review the Submission Instructions for guidance on completing and submitting this assignment.

Reading
## [Computer Network - AAA (Authentication, Authorization and Accounting)](https://www.geeksforgeeks.org/computer-network-aaa-authentication-authorization-and-accounting/)

1. Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.
- **Authentication**<br>*The process by which it can be identified that the user, which wants to access the network resources, valid or not by asking some credentials such as username and password. Common methods are to put authentication on console port, AUX port, or vty lines. 
As network administrators, we can control how a user is authenticated if someone wants to access the network. Some of these methods include using the local database of that device (router) or sending authentication requests to an external server like the ACS server. To specify the method to be used for authentication, a default or customized authentication method list is used.*<br>For example like the ones you see in movies or tv shows where a character would knock on the door and the door has a sliding peephole so they can look at and communicate with you. They will ask for verification or what's your purpose being there.
- Authorization<br>*It provides capabilities to enforce policies on network resources after the user has gained access to the network resources through authentication. After the authentication is successful, authorization can be used to determine what resources is the user allowed to access and the operations that can be performed.*<br>*For example, if a junior network engineer (who should not access all the resources) wants to access the device then the administrator can create a view that will allow particular commands only to be executed by the user (the commands that are allowed in the method list). The administrator can use the authorization method list to specify how the user is authorized to network resources i.e through a local database or ACS server.*
- *Accounting<br>It provides means of monitoring and capturing the events done by the user while accessing the network resources. It even monitors how long the user has access to the network. The administrator can create an accounting method list to specify what should be accounted for and to whom the accounting records should be sent.*

2. What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?
- If the ACS server fails to authenticate, the administrator should mention using the local database of the device as a backup, in the method list, to implement AAA.
3. What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.
- The client or Network Access Server (NAS) sends authentication requests to the ACS server and the server takes the decision to allow the user to access the network resource or not according to the credentials provided by the user. 

## [RADIUS Concepts](https://wiki.freeradius.org/guide/Concepts)

1. [What are the benefits of using RADIUS for authentication and authorization?](https://www.rfc-editor.org/rfc/rfc2865)
- This protocol is widely implemented and used.  Experience has shown
   that it can suffer degraded performance and lost data when used in
   large scale systems, in part because it does not include provisions
   for congestion control.  Readers of this document may find it
   beneficial to track the progress of the IETF's AAA working group,
   which may develop a successor protocol that better addresses the
   scaling and congestion control issues.
2. What is RADIUS and what does it stand for?
-  **Remote Authentication Dial In User Service (RADIUS)**<br>[RADIUS is a client-server protocol and software that enables remote access servers to communicate with a central server to authenticate dial-in users and authorize their access to the requested system or service.](https://www.techtarget.com/searchsecurity/definition/RADIUS)
3. Research: [What encryption algorithms does RADIUS use?](https://www.skillset.com/questions/which-of-the-following-types-of-encryption-is-used-by-radius-server)
- The RADIUS sever use a symmetric encryption method. This means that private keys are used during authentication to the server. ECC (elliptic curve cryptography) and Quantum is not relevant here. Radius can operate over TLS, which is asymmetric to establish the connection.

<br><br>Videos
<br>[Authentication Methods](https://www.professormesser.com/network-plus/n10-008/n10-008-video/authentication-methods-n10-008/)
<br>[Defense in Depth](https://www.professormesser.com/network-plus/n10-008/n10-008-video/defense-in-depth-n10-008/)
<br>[RADIUS and TACACS](https://www.professormesser.com/security-plus/sy0-401/radius-and-tacacs-2/)
[Kerberos](https://www.professormesser.com/security-plus/sy0-401/kerberos-2/)

## Things I want to know more about
- are there any alternative for RADIUS?