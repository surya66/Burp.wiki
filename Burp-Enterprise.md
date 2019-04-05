

![](https://github.com/surya66/Burp/blob/master/BurpEnt.PNG)

# Key features of Burp Suite Enterprise Edition

* Server installation with a scalable architecture, and a distributed **agent pool** able to scan indefinitely many web sites in parallel.  
* Ability to configure details of all your organization's web sites, reflecting your organization's structure.  
* Perform vulnerability scans on demand or on a schedule, on a one-off basis or regularly recurring.  
* Multi-user access with role-based access control.  
* CI/CD integration able to work with any CI system.  

# Product Architecture:  

![Burp Ent Architecture](https://portswigger.net/burp/documentation/enterprise/images/enterprise-1.svg)

https://portswigger.net/burp/documentation/enterprise/getting-started/architecture


# Scanner:

* **Crawling for content** - This involves navigating around the application, following links, submitting forms, and logging in where necessary, to catalog the content of the application and the navigational paths within it.  
* **Auditing for vulnerabilities** - This involves analyzing the application's traffic and behavior to identify security vulnerabilities.
* **Able to automatically handle sessions**
* **Crawl with multiple logins**.

# Organizing Scans:
   
   Organization structure : create folders as organization names  
   Ask your organization about the structure of org Apps. and how they are identified.  

![](https://portswigger.net/cms/images/e8/25/d25b6e832900-article-site_restrictions.png)

# Role Based Access Controls (RBAC) 
   
   Control who can access folders by creating Groups and assigning restrictions to the Groups.  
   Make sure one team cannot see scans belong to other team. Use Burp Groups.  
   Control user Access with Roles. Create Admin role, Scan + Results roles etc..  

 ![](https://portswigger.net/cms/images/96/85/6f2a67b76a7c-article-users.png)

![](https://portswigger.net/cms/images/2c/42/8f5e06fcb2af-article-groups.png)


# Scans:


## Scan Configurations : 
Built-in configurations: that are useful for common purposes. For example, performing a fast crawl, or an audit only for critical vulnerabilities.  

Define Custom configurations : create site specific configuration library to load during the scans. 
   Create Custom Scan confguration in **Burp Pro** and load them in Burp Enterprise. These custom scans should be site specific. ForExample: fast crawl, find critical vul. etc..

   Best Practice :  if we are creating scan for the first time : create Crawl scan , verify the coverage and then run actual vul. scan.

Scan details
For recurring scans, counts of issues that are **new, resolved, repeated, and regressed**, as compared with the previous scan.  

The **scan status, duration, and metrics**.  

The agent that performed the scan.

## Scheduler

Define Blackout periods while creating scans


# CI Integration :  

you can configure builds in your CI system to drive **scans per commit** or on a **schedule**, and **fail software builds** when certain issues are reported. 


* There are out-of-box plugins for **Jenkins** and **TeamCity** or **Generic CI driver**   
 
* Break builds based on Severity  
     
* Built-in support for JIRA Integration  

**Jenkins Plug-in**

![](https://portswigger.net/cms/images/f1/3e/c9c6e2e944bd-article-jenkins_ci_plugin.png)


**Generic plug-in for any CI tool**  

![](https://portswigger.net/cms/images/f4/7d/ec58e65de93c-article-ci_driver.png)


# REST API: 

![](https://portswigger.net/cms/images/16/ce/ca50b8c3529f-article-rest_api_documentation.png)  

https://portswigger.net/blog/burps-new-rest-api


# Email Settings : 

New users get notified to create accounts. Need email from which email to send notifications

Ref: 

https://portswigger.net/burp/documentation/enterprise

# Licensing and pricing
* Server installation with 1 agent: **$3999**
* Each additional agent: **$399**

Pricing is per year.  
There are **no restrictions on numbers of users or the number of distinct web sites** that can be scanned.  

# Product roadmap  

* Reporting of the delta between repeat scans, to see which issues have appeared or been resolved.
* Integration with JIRA and other issue tracking software.
* Ability to mark false positive issues.
* Agent affinity to specific web sites.
* Exporting of HTML audit reports.
* Email notifications.
* Support for Burp extensions.
* Automatic clean-up of old scan data.

# Pros:

* uses Burp's Pro's matured vulnerability scanner 
* Rich extension market.   
   Example: retire.js extension to find vulnerabilities in open source JavaScript frameworks.  
ref:https://portswigger.net/bappstore

# Cons: 

Currently supports only form based Authentication. Does not support LDAP or SSO.  
Agent Affinity: Cannot assign Agent to a scan.  
Poor in-built AJAX Crawler.  
  crawljax extension can be used to overcome this  
  https://portswigger.net/bappstore/371cebe47d8d4049a92dc03b66e1105f

May need Burp Pro to configure complex scans.  
Product Support may be slow when compared to support you get with commercial tools.