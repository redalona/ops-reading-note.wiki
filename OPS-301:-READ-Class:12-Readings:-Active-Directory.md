Now that we know what a Domain Controller is, Being able to group different privileges under the Domain Controller is the next process to creating a better environment.
Readings: 
# Active Directory

Below you will find reading material and additional resources that support today’s topic and the upcoming lecture.

Review the Submission Instructions for guidance on completing and submitting this assignment.
Reading

## [What is Active Directory?](https://www.cyberark.com/what-is/active-directory/)

1.     What exactly is “Active Directory” and are the key services it provides?
- Active Directory (AD) is Microsoft’s directory and [identity management](https://www.cyberark.com/what-is/iam/) service for Windows domain networks. It was introduced in Windows 2000, is included with most MS Windows Server operating systems, and is used by a variety of Microsoft solutions like Exchange Server and SharePoint Server, as well as third-party applications and services.
<p> AD is made up of a number of different directory services, including:

- **Active Directory Domain Services (AD DS)** – the core Active Directory service used to manage users and resources.
<br><br>**Active Directory Lightweight Directory Services (AD LDS)** – a low-overhead version of AD DS for directory-enabled applications.
<br><br>**Active Directory Certificate Services ([AD CS]**(https://searchwindowsserver.techtarget.com/definition/Active-Directory-Certificate-Services-AD-CS)) – for issuing and managing digital security certificates.
<br><br>**Active Directory Federation Services ([AD FS]**(https://searchmobilecomputing.techtarget.com/definition/Active-Directory-Federation-Services-AD-Federation-Services)) – for sharing identity and access management information across organizations and enterprises.
<br><br>**Active Directory Rights Management Services** ([AD RMS](https://searchwindowsserver.techtarget.com/definition/Microsoft-Active-Directory-Rights-Management-Services-AD-Rights-Management-Services)) – for information rights management (controlling access permissions to documents, workbooks, presentations, etc.)</p>

2.     What are the differences between a domain, forest, and tree in Active Directory?

### AD Data Structures

- <p>Active Directory stores information about network users (names, phone numbers, passwords, etc.) and resources (servers, storage volumes, printers, etc.) in a hierarchical structure consisting of domains, trees, and forests.<br><br>A domain is a collection of objects (e.g. users, devices) that share the same Active Directory database. A domain is identified by a DNS name like company.com.<br><br>A tree is a collection of one or more domains with a contiguous namespace (they have a common DNS root name like marketing.company.com, engineering.company.com, and sales.company.com).<br><br>A forest is a collection of one or more trees that share a common schema, global catalog, and directory configuration—but aren’t part of a contiguous namespace. The forest typically serves as the security boundary for an enterprise network.</p>

Objects within a domain can be grouped into organizational units (OUs) to simplify administration and policy management. Administrators can create arbitrary organizational units to mirror functional, geographical, or business structures, and then apply group policies to OUs to simplify administration. OUs also make it easier to delegate control over resources to various administrators.

3. How can objects (e.g. users, devices) within a domain be grouped?
- Objects within a domain can be grouped into organizational units (OUs) to simplify administration and policy management. Administrators can create arbitrary organizational units to mirror functional, geographical, or business structures, and then apply group policies to OUs to simplify administration. OUs also make it easier to delegate control over resources to various administrators.

4. Explain the benefits of Active Directory, as you would to a family member.
Active Directory provides a variety of functional and business benefits, including:

- Security – Active Directory helps businesses improve security by controlling access to network resources.
- Extensibility – companies can easily organize Active Directory data to align with their organizational structure and business needs.
- Simplicity – administrators can centrally manage user identities and access privileges across the enterprise, helping businesses simplify management and reduce operations expenses.
- Resiliency – Active Directory supports redundant components and data replication to enable high availability and business continuity.

## Videos

### [DHCP Overview](https://www.professormesser.com/network-plus/n10-008/n10-008-video/dhcp-overview-n10-008/)
### [Configuring DHCP](https://www.professormesser.com/network-plus/n10-008/n10-008-video/configuring-dhcp-n10-008/)
