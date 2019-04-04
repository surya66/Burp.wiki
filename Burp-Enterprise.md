Links: 

https://portswigger.net/burp/documentation/enterprise

Configure details of your organization's web sites.
Schedule scans and view the results.
Use a scalable pool of agents to distribute work and grow according to your needs.
Give access to your team, protected by role-based access control (RBAC).
Integrate with your CI system via the REST API.
Ref: 
# Scanner:

* Crawler
* Able to automatically handle sessions
* Detect changes in application state
* Crawl with multiple logins.

# Organizing Scans:
   
   Organization structure : create folders as organization names  
   Ask your organization about the structure of org Apps. and how they are identified.  



# Role Based Access Controls (RBAC) 
   
   Control who can access folders by creating Groups and assigning restrictions to the Groups.  
   Make sure one team cannot see scans belong to other team. Use Burp Groups.  
   Control user Access with Roles. Create Admin role, Scan + Results roles etc..  

 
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


# Agents
      


# CI Integration : 

    There are out-of-box plugins for **Jenkins **and **TeamCity **or Generic CI driver
    
    Break builds based on Severity

    ## JIRA Integration

# REST API: 

https://portswigger.net/blog/burps-new-rest-api

Product Updates: 
   Disable automatic update, update at specific times to minimize down time.
    

# Email Settings : 

New users get notified to create accounts. Need email from which email to send notifications

Ref: 

https://portswigger.net/burp/documentation/enterprise


