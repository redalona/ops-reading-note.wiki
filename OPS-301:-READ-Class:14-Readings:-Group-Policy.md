After setting up Active Directory and Creating a Organizational Unit, We can then set privileges for each organizational unit on what things they can do.


Readings: 
# Group Policy
Below you will find reading material and additional resources that support today’s topic and the upcoming lecture.

Review the Submission Instructions for guidance on completing and submitting this assignment.

Reading
## [What is Group Policy and What Role Does It Play in Data Security](https://www.lepide.com/blog/what-is-group-policy-gpo-and-what-role-does-it-play-in-data-security/)

1. What role does Group Policy play in Windows Active Directory?
- Group Policy is a feature of Windows that facilitates a wide variety of advanced settings that network administrators can use to control the working environment of users and computer accounts in Active Directory. It essentially provides a centralized place for administrators to manage and configure operating systems, applications, and users’ settings.

2. Name and describe different ways GPOs can benefit security.
- The benefits of Group Policy are not limited solely to security, there are a number of other advantages that are worth mentioning.<p>**Password Policy**: Many organizations are operating with relaxed password policies, with many users often having passwords set to never expire. Passwords that aren’t regularly rotated, are too simple or use common passphrases are at risk of being hacked through brute force. GPOs can be used to establish password length, complexity and other requirements.</p><p>**Systems Management**: GPOs can be used to simplify tasks that are at best mundane and at worst critically time-consuming. You can save yourself hours and hours of time configuring the environment of new users and computers joining your domain by using GPOs to apply a standardized, universal one.</p><p>**Health Checking**: GPOs can be used to deploy software updates and system patches to ensure your environment is healthy and up to date against the latest security threats.</p>
3. How can the acronym “LSDOU” help you figure out which policies are in effect?
- The order in which GPOs are processed affects what settings are applied to the computer and user. The order that GPOs are processed is known as LSDOU, which stands for local, site, domain, and organizational unit. The local computer policy is the first to be processed, followed by the site level to domain AD policies, then finally into organization units. If there happen to be conflicting policies in ***LSDOU***, the last applied policies win out.

Videos
<br>[Wireless Standards](https://www.professormesser.com/network-plus/n10-008/n10-008-video/wireless-standards-n10-008/)
<br>[Wireless Technologies](https://www.professormesser.com/network-plus/n10-008/n10-008-video/wireless-standards-n10-008/)
[Wireless Encryption](https://www.professormesser.com/network-plus/n10-008/n10-008-video/wireless-encryption-n10-008/)