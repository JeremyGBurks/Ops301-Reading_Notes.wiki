## What is Group Policy (GPO) and What Role Does It Play in Data Security?

### Summary
What is group policy?  
"...it provides a centralized place for administrators to manage and configure operating systems, applications and users’ settings". 
They can increase the security of user’s computers and help against insider threats and external attacks. 
What is GPO?  
GPO (Group Policy Object) is a "group of settings that are created using the Microsoft Management Console (MMC) Group Policy Editor."
They can be associated with numerous Active Directory containers, sites, domains, or organizational units (OUs). 
AD (Active Directory) applies GPOs in the same logical order; local policies, site policies, domain policies and OU policies. 

***

They can be used in numerous ways to help improve security:  
* Determine the home page that a user sees when they launch their internet browser after logging onto the domain
* Define which network connected printers appear on the list of available printers after a user in a specific Active Directory OU logs onto the domain
* Tweak a number of security protocols and practices, such as restricting internet connection options, programs and even screen time.

***
 
GPOs are processed in the order LSDOU:  
* Local
* Site
* Domain
* Organizational Unit 

***

GPOs "...can help you implement a policy of least privilege where your users only have the permissions they require to do their job". 

***

Benefits of GP for data security
* Password policy
* Systems management
* Health checking

***

There are also limitations to GPOs such as:  
* Isn't the most user-friendly console
* Updates are undertaken randomly every 90 to 120 minutes whenever the computer gets rebooted
* GPOs are not immune to cyber attacks 

***

### New Vocab
No new vocab was introduced in this reading

***

### Why this reading matters in relation to topics covered in class
This reading directly relates to the topic introduced on Tuesday and is part of our lab this Wednesday. This reading was really helpful. 

***

### Sources cited
[--Article--](https://www.lepide.com/blog/what-is-group-policy-gpo-and-what-role-does-it-play-in-data-security/)