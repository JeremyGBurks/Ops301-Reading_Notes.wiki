## What Is Active Directory? (AD)

### Summary
According to the article, "Active Directory (AD) is Microsoft’s directory and identity management service for Windows domain networks". 
AD has a number of different directory services. 
* Active Directory Domain Services (AD DS)--This is the core service used to manage users and resources.
* Active Directory Lightweight Directory Services (AD LDS)--A low-overhead version of AD DS. 
* Active Directory Certificate Services (AD CS)--This service issues and manages digital security certificates.
* Active Directory Federation Services (AD FS)--This service is used for sharing identity and access management information across organizations and enterprises.  
* Active Directory Rights Management Services (AD RMS)--This is used for information rights management.  

There are some fundamental capabilities and features of AD such as:
* "A schema that defines the classes of objects and attributes contained in the directory"
* "A global catalog that contains detailed information about every object in the directory"
* "A query and index mechanism that allows users, administrators, and applications to efficiently find directory information."
* "A replication service that disseminates directory data across the network" 

AD makes use of other security/networking protocols such as LDAP, DNS, "Microsoft’s version of the Kerberos authentication protocol".
AD domain services is the primary ADS. It authenticates users and controls access to network resources.  
A server that is running AD DS is called a domain controller.  
Most Windows domain networks have two or more domain controllers.
* A primary domain controller and 
* One or more backup domain controllers for resiliency.

### AD Data Structures 
Active Directory stores information about network users such as their name and passwords as well as resources like servers and storage volumes. This is done in a in a "hierarchical structure consisting of domains, trees, and forests".  
* Domain: This is a collection of objects that share the same Active Directory database.
* Tree: This is a collection of one or more domains with a contiguous namespace
* Forest: This is a collection of one or more trees that share a common schema, global catalog, and directory configuration—but aren’t part of a contiguous namespace. The forest serves as a security boundary for enterprise networks.

* Objects within a domain can be grouped together into OUs ---Organizational Units---. This simplifies admin and policy management. "OUs also make it easier to delegate control over resources to various administrators."  

AD has business benefits like:
* Security--Controlling access to network resources
* Extensibility--Can easily organize it data to align with their structure and business needs
* Simplicity--Can centrally manage user identities and access privileges across the enterprise and reduce operating expenses. 
* Risiliancy--"supports redundant components and data replication to enable high availability and business continuity". 

***

### New Vocab
Schema--"A schema in computer programming is the organisation or structure for a database."  
Contiguous--"In general, contiguous refers to an object that is adjacent to another object."
Extensibility--“The quality of being designed to allow the addition of new capabilities or functionality. It is a measure of the ability to extend a system and the level of effort required to implement the extensions"

***

### Why this reading matters in relation to material introduced this week
We are in the midst of learning about Windows Server, AD, and AD DS so this reading was extremely helpful and informative. 

***

### Sources Cited
* [What Is Active Directory?--Article--](https://www.cyberark.com/what-is/active-directory/)
* [What is a Schema?](https://techmonitor.ai/what-is/what-is-schema-4944519)
* [What Is Contiguous? ](https://www.computerhope.com/jargon/c/contiguo.htm#:~:text=In%20general%2C%20contiguous%20refers%20to,the%20information%20is%20written%20contiguous.)
* [What is Extensibility? ](https://www.propelplm.com/articles/what-is-extensibility#:~:text=In%20software%20engineering%2C%20extensibility%20is,required%20to%20implement%20the%20extensions.)
