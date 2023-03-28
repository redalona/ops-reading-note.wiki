Domain controller gives you more control and advantage than just having a simple windows builtin in program that lets you limit access to a user.
Readings: 
# Domain Controller

Below you will find reading material and additional resources that support today’s topic and the upcoming lecture.

Review the Submission Instructions for guidance on completing and submitting this assignment.
Reading

## [What is a Windows Domain and How Does It Affect My PC?](https://www.howtogeek.com/194069/what-is-a-windows-domain-and-how-does-it-affect-my-pc/)
1. Explain the role of a Domain Controller?
- Windows domains provide network administrators with a way to manage a large number of PCs and control them from one place. One or more servers — known as domain controllers — have control over the domain and the computers on it.
2. What is the benefit of being able to login with the same username and password on any computer joined to the domain? What are the security risks?
- When a computer is joined to a domain, it doesn’t use its own local user accounts. User accounts and passwords are managed on the domain controller. When you log into a computer on that domain, the computer authenticates your user account name and password with the domain controller. This means you can log in with the same username and password on any computer joined to the domain.
3. Describe how group policies are used in domains?
- Network administrators can [change group policy settings](https://www.howtogeek.com/school/using-windows-admin-tools-like-a-pro/lesson9/) on the domain controller. Each computer on the domain will get these settings from the domain controller and they’ll override any local settings users specify on their PCs. All the settings are controlled from a single place. This also “locks down” the computers. You probably won’t be allowed to change many system settings on a computer joined to a domain.
4. In what other ways can you think of that domains could be used beyond what was presented in the reading?
- It can be used in school or companies that manages a lot of computers.

Skim

    [Top 10 Dangerous DNS Attacks Types and The Prevention Measures](https://cybersecuritynews.com/dns-attacks/)

Videos

    [Overview of DNS](https://www.professormesser.com/network-plus/n10-008/n10-008-video/an-overview-of-dns-n10-008/)
    [DNS Record Types](https://www.professormesser.com/network-plus/n10-008/n10-008-video/dns-record-types-n10-008/)