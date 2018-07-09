# Access needed to complete the Change Management Process
_This has to be done using IE, doesn't work in Edge/Chrome/Modern browsers_
* Navigate to the [Diamond System Roles Access Management](http://requestcenter.jvservices.com/RequestCenter/myservices/navigate.do?query=orderform&sid=315&layout=&userid_for_service_search=194587&)
  * _If the link doesn't work search Request Center. Click "Diamond Systems Access Request" in the top right cell. Click "Request" link that is on the far right side of the Services box_
*  You should see your information appear listing your Manager/Supervisor and your Existing Roles
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/sap/sap_change_1.PNG)

* Click on the "Add new roles" in the Request Type
1. Select "Browse work process and sub work process"
2. Select "Manage Information" for the work process
3. Select "Non Prod" for the Sub Work Process"
4. Select "Change Developer" for the Role Name
5. Click "Add request to the list for submitting"
6. Repeat steps 1-5 for "Change Manager"_This role may be limited to a certain number for the center_, "Change Requester", and "Change Tester"
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/sap/sap_change_2.PNG)

* Click the "Submit Order" at the bottom of the screen to complete your request
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/sap/sap_change_3.PNG)

# Defect Creation Process
A defect has to be created so that the work done to move the changes into production can be tracked.
* Navigate to [Application Lifecycle Management](http://downeapvm072:8080/qcbin/start_a.jsp).
* Enter your uid and network password
* Click Authenticate and leave the Domain and Project as what came through.
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/sap/sap_change_4.PNG)

* Click "New Defect"
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/sap/sap_change_5.PNG)
* Fill out the following information:
  * **Defect Status:** Fix Required
  * **Workstream:** Market Sell
  * **Business Process/ Area:** Pricing _This will become DMC once it is added_
  * **Defect Category:** Enhancement
  * **Defect Severity:** S3-Moderate
  * **Priority:** P3-Medium
  * **Assigned To:** Select your ID _You will change it when you are ready to move the change to TRD_
  * **Assigned Team:** Market Sell
  * **Region:** North America
  * **System:** ECC
  * **Environment / Client:** PRD - 500
  * **Detected in Test Stage:** IBW
  * **Detected in Release:** Production Target Phase
  * **Summary:** _Add a summary of the changes that are being made_
* Switch to the "Production" tab
  * **Description of Change:** _Give a short description of the change_
  * **Change Document Number:** _Leave blank, will fill in once CR is created below_
  * **Migration Requestor:** _Put yourself_
  * **Production Approver:** _Put yourself or whoever will approve production_
  * **Production Target Date:** _Date you want the change to move to production, moves on Thursday at 5pm EST_
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/sap/sap_change_6.PNG)

# Change Request/Change Document/Transport Request Creation
_Now a change request has to be created that will contain the Change Document that will create the Transport Requests that will be used to move the SAP changes_
* Navigate to [Change Request Management](https://pxd.dow.com:8232/sap(bD1lbiZjPTEwMCZkPW1pbg==)/bc/bsp/sap/crm_ui_start/default.htm) _If the link doesn't work you have to go to PXD via the sap guid and then use SM_CRM transaction_
* Click the "Request for Change" link under the "Change Request Management" tab
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/sap/sap_change_7.PNG)

* General Data
  * **Description:** Add a valid description of your changes
  * **Change Manager:** Add yourself if you are a change manager or a valid change manager from the DMC
* Category
  * **Change Type:** Standard Change
  * **Process/Work:** MS
  * **Sub-Process:** Digital Marketplace Ctr
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/sap/sap_change_8.PNG)

* Description of change
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/sap/sap_change_9.PNG)

Now that everything has been set up you can start moving the change request through the different gates.
* Under "Actions" click "Set Request for Change to "Validation".  Save the changes
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/sap/sap_change_10.PNG)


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
 
