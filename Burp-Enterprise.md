Links: 

https://portswigger.net/burp/documentation/enterprise


Configuring details of your Org.
Websites

Scheduling scans and viewing Results

Use Agents

Give Access to Team with Role Based Access Controls

Integrate Scanning with CI/CD tools



# Organizing Scans:
   

   Organization structure : create folders as organization names


   Ask your organization about the structure of org Apps. and how they are identified. 


# Role Based Access Controls (RBAC) 
   
   Control who can access folders by creating Groups and assigning restrictions to the Groups.


   Make sure one team cannot see scans belong to other team. Use Burp Groups.

   Control user Access with Roles. Create Admin role, Scan + Results roles etc..

 
# Scans:


## Scan Configurations : 
   
Define Custom configurations : create site specific configuration library to load during the scans. 
   Create Custom Scan confg. in Burp Pro and load them in Burp Enterprise. These custom scans should be site specific. For 

example: fast crawl, find critical vul. etc..

   Best Practice :  if we are creating scan for the first time : create Crawl scan , verify the coverage and then run actual vul. scan.

Automatic clean up of old scans 


## Scheduler

Define Blackout periods while creating scans


# Agents
      
To DO : What is the recommended Agent count per Agent? 


# CI Integration : 

    There are out-of-box plugins for **Jenkins **and **TeamCity **or Generic CI driver
    
    Break builds based on Severity

    ## JIRA Integration


Product Updates: 
   Disable automatic update, update at specific times to minimize down time.
    

# Email Settings : 

New users get notified to create accounts. Need email from which email to send notifications
