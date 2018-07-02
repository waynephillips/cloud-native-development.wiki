## Short cuts
* /n
  * Opens a new window

## Transactions
http://www.easymarketplace.de/transactions.php

* se11
  * Displays table structure
* se16
  * Displays table data
* [se21](http://www.saptransactions.com/codes/SE21/)
  * Displays information around packages so you can understand all of the tables, functions, methods and transactions that were developed as part of a change
* [SEGW](https://blogs.sap.com/2013/03/26/netweaver-gateway-t-code-summary/)
  * Opens up the gateway service builder

## Tips
### Export Data structure
* Go to SE15 > ABAP Dictionary > Fields > Table Fields, double-click
* Enter desired table name, execute
* You now have the Fields & Descriptions and if you want everything select the "Complete List" button
* Then, download the list as usual System > List > Save > Local File, select Spreadsheet

### Test SAP Gateway Client
* Go to T2A
* /IWFND/MAINT_SERVICE
* Select /Dow/MS_REBATE_TRACKER_SRV
* Click the SAP Gateway Client button towards the bottom.  It has a wrench icon on it
* Select the entity you wish to test against using the EntitySets button towards the top
* When you have the correct entity, selectors, filters, ect in your Request URI click the Execute button on the left of the menu that contains EntitySets
# HP Application Lifecycle Management

# Change Management
_The following are the notes from Bill Pritchett on how to manage transports_
**These instructions are still in rough draft and the first time that someone attempts to follow them please reach out to austin.kimmel@dowcorning.com and bpritchett@dow.com**


* Log into ```PXD``` via the SAP login
* Execute ```SM_CRM``` transaction

Starts with Change Request
Check the Approval assignment block
Next to your name - there is an activity drop down , just need to select "Approved" 
Put in your initials in the comments 
Save 
 
If the request has no scope items, do this: 
  - Select any valid project, any valid wave (WAVE2018)
  - Make sure it has Category Values (Level 1: Standard Change, Level 2: MS, Level 3: Pricing (or whatever)
 
After those things are assigned, the action of "Release for Development" should be available
That creates the Change Doc
 
To create the TR, go into the Change Doc and find assignment block "Transport Management"
Click on "Transport Request" 
Choose the appropriate "System and Client" (Note: VCX is the CRM system, VRX is for NRD-110, where most originate)
Specify the developer as the user
Click Create
Specify Workbench Request for ABAP work
TR is created
 
 
See Jesse's Change Request 7000035714 in case of issues/questions.  That request had two systems in scope -- VCX and VRX - so two change docs were generated from it when it was approved.  Only the change doc for VRX was used for creating a transport, since only NRD>PRD was involved.
 

