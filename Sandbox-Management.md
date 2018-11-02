# Managing Sandboxes

Working with sandboxes is a click-heavy process. A stale sandbox is an easy way to accidentally introduce bugs into your release process. If you want to refresh several, or if you want to create a process for regular refreshes the Salesforce CLI can help

## Prerequisites

### Org Authorizations

In order to perform these commands you will need to have authorized your production org with the Salesforce CLI with a user ID that has permissions to work with the setup menu with the "Customize Application" permission. 

To mitigate risks in this instance, you may want to make this user have reduced data access and visibility permissions. 

### Objects Involved

- **SandboxInfo:** Metadata about each individual sandbox (name, description, license, etc.)
- **SandboxProcess:** Stores sandbox status data during the async refresh process

Note these are all tooling API objects, requiring the `-t` flag.

### Relevant SFCLI Commands

    sfdx force:data:record:create
    sfdx force:data:record:update
    sfdx force:data:soql:query

## Recipes

### List Sandboxes Status

List statuses for the 20 most recent sandboxes associated with the org requested.  

    > sfdx force:data:soql:query -t -u *OrgUserOrAlias* -q 'SELECT SandboxName,Status,CopyProgress,AutoActivate,SandboxOrganization,StartDate FROM SandboxProcess ORDER BY ActivateDate DESC LIMIT 20'

SOQL Query commands can be verbose to type, so let's break down the SOQL Query for better understanding

    SELECT SandboxName,  <--- which fields to display data from
           Status,
           CopyProgress,
           AutoActivate,
           SandboxOrganization,
           StartDate 
    FROM SandboxProcess   <--- the object to query
    ORDER BY ActivateDate DESC   <--- show the most recent records at the top
    LIMIT 20   <--- Only show us the first 20

### Create Sandbox

### Refresh Sandbox

### Get Single Sandbox Status