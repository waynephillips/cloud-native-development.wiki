# Common Transaction Codes
_The following are common transactions codes that are useful to know_

# HP Application Lifecycle Management

# Transport Management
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
 

