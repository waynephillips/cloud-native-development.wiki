### Obtain Access
*  [Application Lifecycle Management Access](#request-access-to-application-lifecycle-management)
*  [Change Request Access](#change-request-access)

### SOLMAN Documentation 
*  [Solution Manager Documentation](#solman-documentation)
*  [SOLMAN Request Access](#solman-request-access)

### Change Management Process
*  [Create Defect](#defect-creation-process)
*  [Create Change Request](#change-request)
*  [Create Change Document](#change-document)
*  [Create Transport Request](#transport-request)
*  [Move to TRD](#to-trd-test)
*  [Move to PRD](#to-prd-prod)

### Other Defects
*  [Add security](#add-security)
*  [Schedule Program](#schedule-a-program)

### Common Issues
*  [Random Warnings](#random-warnings)
*  [Access Issue](#access-issue)

***

# Access needed to complete the Change Management Process
## Request Access to Application Lifecycle Management
Follow instructions here: https://workspaces.bsnconnect.com/sites/BsgItGloDSSCOE/TPS/Lists/QualityCenterAccessRequestForm/MyItems.aspx

Fill out the form with the following information:

**Images needs to include DIAMOND_SYSTEMS_DSS_Core_Releases**
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_25.PNG)
* **User ID:** Your user ID
* **Last Name, First Name:** Enter your last name, first name and then select your account
* **ALM Role:** Defect Triage
* **QC Project:** DIAMOND_SYSTEMS_Prod_Support & DIAMOND_SYSTEMS_DSS_Core_Releases 
* **Team:** Market Sell
* **Comments:** _Optional_
* **Submission Date:** Select current date
Click Save

## Change Request Access
_This has to be done using IE, doesn't work in Edge/Chrome/Modern browsers_
* Navigate to the [Diamond System Roles Access Management](http://requestcenter.jvservices.com/RequestCenter/myservices/navigate.do?query=orderform&sid=315&layout=&userid_for_service_search=194587&)
  * _If the link doesn't work search Request Center. Click "Diamond Systems Access Request" in the top right cell. Click "Request" link that is on the far right side of the Services box_


![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_1.PNG)
*  You should see your information appear listing your Manager/Supervisor and your Existing Roles


![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_2.PNG)
* Click on the "Add new roles" in the Request Type
1. Select "Browse work process and sub work process"
2. Select "Manage Information" for the work process
3. Select "Non Prod" for the Sub Work Process"
4. Select "Change Developer" for the Role Name
5. Click "Add request to the list for submitting"
6. Repeat steps 1-5 for "Change Manager"_(This role may be limited to a certain number for the center)_ , "Change Requester", and "Change Tester"


![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_3.PNG)
* Click the "Submit Order" at the bottom of the screen to complete your request

# Solution Manager Documentation
Overview of process and documentation management in SOLMAN (initial training given to users):
* Navigate to [Training Materials](https://workspace.bsnconnect.com/sites/NEA/MnT/solmanuser/Solution%20Manager%20Pages/Training%20Materials.aspx)

# SOLMAN Request Access
CoE website, including material covering requesting access to SOLMAN:
* Navigate to [CoE website](https://workspaces.bsnconnect.com/sites/BsgItGloDSSCOE/SitePages/Home.aspx)
- SOLMAN Roles (request via Request Center per user).
- 1028 – Solution Manager Project Manager (Read Only)
- 403 – Solution Manager - Project Designer (edit/create access) roles
- 1093 – Solution Manager - RICEFW / Development Governance

# Defect Creation Process
A defect has to be created so that the work done to move the changes into production can be tracked.
* Navigate to [Application Lifecycle Management](http://downeapvm072:8080/qcbin/start_a.jsp) in IE.


![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_4.PNG)
* Enter your uid and network password
* Click Authenticate and leave the Domain and Project as what came through.


![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_5.PNG)
* Click "New Defect"


![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_6.PNG)
* Fill out the following information:
   * **Summary:** _Add a title of the changes that are being made_ (This is at the top of screen and is easy to overlook)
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
 
* Switch to the "Production" tab
  * **Description of Change:** _Give a short description of the change_
  * **Change Document Number:** _Leave blank, will fill in once CR is created below_
  * **Migration Requestor:** _Put yourself_
  * **Production Approver:** _Put yourself or whoever will approve production_
  * **Production Target Date:** _Date you want the change to move to production, moves on Thursday at 5pm EST_
* Click submit

# Change Request/Change Document/Transport Request Creation
## Change Request
_Now a change request has to be created that will contain the Change Document that will create the Transport Requests that will be used to move the SAP changes_
* Navigate to [Change Request Management](https://pxd.dow.com:8232/sap(bD1lbiZjPTEwMCZkPW1pbg==)/bc/bsp/sap/crm_ui_start/default.htm) in IE _If the link doesn't work you have to go to PXD via the sap guid and then use SM_CRM transaction_


![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_7.PNG)
* Click the "Request for Change" link under the "Change Request Management" tab


![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_8.PNG)
* General Data
  * **Description:** Add a valid description of your changes
  * **Sold-To Party:** Click the search box and then do an open search.  Select 113, The Dow Chemical Company.
  * **Change Manager:** Add yourself if you are a change manager or a valid change manager from the DMC
* Processing Data
  * **Priority:** 3 - Medium
* Category
  * **Change Type:** Standard Change
  * **Process/Work:** MS
  * **Sub-Process:** Digital Marketplace Ctr


![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_9.PNG)
* **Description of change:** Explain the changes in as much detail that is needed


Now that everything has been set up you can start moving the change request through the different gates.


![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_10.PNG)
* Under "Actions" click "Set Request for Change to "Validation".  Save the changes


![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_11.PNG)
* In the Change Planning section, change the Approval Procedure to "Change Request Approval Procedure"


![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_12.PNG)
* Under "Actions" click "Release for Approval". Save the changes
 
* Scroll down to the Implementation Data


![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_13.PNG)
* Click the search box next to the Change Cycle/Phase.  Select WAVE2018 Support
* Save changes

* Scroll down to Scope

* Click the Insert button
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_14.PNG)
  * Select "Normal Change ZMMJ" as the transaction type title.
  * Click the search button in the configuration item.
  * Search on VRX and select VRX 0020268915 500. _This might change for next year_


* Scroll down to Approval


![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_15.PNG)
  * Select Approved for the Activity
  * Enter in approval comments

* Save changes
* Under Action select "Release for Development"


![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_16.PNG)
* At this time a change document will be created.  Navigate to the scope and click on the transaction number

## Change Document
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_17.PNG)
* The change document will start off in view mode, you have to click the edit button at the top


![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_18.PNG)
* Go to actions and select "Set In Development". Click save
* In the transport management section, click the Transport Request


![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_19.PNG)
* Leave "Short Description" and "System and Client" as is.
* Deselect "Customizing Request"
* Change "Request Owner" and "User" to the RICEF developer doing the actual work.
* Click Create (This might take a couple of minute) and then save the Change Document.

## Transport Request
* The Transport request is now created.  You don't have to do anything with that, the RICEF developer will just attach their changes to that. 
* Copy the Transport Request number and send to the RICEF developer


![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_20.PNG)
* Go back into the Defect created in [Application Lifecycle Management](http://downeapvm072:8080/qcbin/start_a.jsp) and add the Transport Number to the Transport List


# Move Changes
## To TRD (Test)
* After the changes have been attached to the transport request, go to the Change Document created in [Change Request Management](https://pxd.dow.com:8232/sap(bD1lbiZjPTEwMCZkPW1pbg==)/bc/bsp/sap/crm_ui_start/default.htm)


![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_21.PNG)
* Select Pass Normal Change to Test under Actions


![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_22.PNG)
* Go into the defect created in [Application Lifecycle Management](http://downeapvm072:8080/qcbin/start_a.jsp) and assign the defect to TM-SCM team.


## To PRD (Prod)
* Go into the defect created in Application Lifecycle Management](http://downeapvm072:8080/qcbin/start_a.jsp)

![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_23.PNG)
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_CAB.PNG)
* Fill out the Production tab.
  * Defects for review at the IBW call need to have the following fields populated in ALM to be selected:
  * Defect Status: Migration to production ready for CAB
  * Assigned to (6A) field: cab - change advisory board
  * Production Target Date: Set to IBW Review Meeting Date
  * Target Phase: Production > IBW


* Attend the IBW [meeting](https://dow.webex.com/dow/j.php?MTID=m279241673eaad05d51c5b94935682dd3) _(contact Mark Hartley  if meeting is incorrect)_ and explain the changes.

# Other Defects
## Add Security
If a new transaction is created, many times a security role will needed to be added to the transaction so that people can access the transaction.  The following steps explain how to complete that process after the transaction has been moved all the way to PRD:
1. Create a defect in ALM.  _See [Defect Creation Process](#defect-creation-process)_
2. Fill out the information the same as there but with the following changes:
  * **Defect Category:** Security/Permissions
  * **Defect Sub Category:** Role Design/Build
  * **Assigned To:** team_tms_security
  * **Assigned Team:** TMS-Security
3. There will be no Transport List and the change can move at any time.

## Schedule a Program
If a transaction/program needs to be scheduled so that it can run daily, weekly, monthly, e.g., follow the steps below:
1. Create a defect in ALM.  _See [Defect Creation Process](#defect-creation-process)_
2. Fill out the information the same as there but with the following changes:
  * **Defect Category:** Batch Jobs
  * **Assigned To:** team_basis
  * **Assigned Team:** TM-Basis
3. There will be no Transport List and the change can move at any time.

# Common Issues
## Random Warnings
### Issue
Random warnings
### Solution
Sometimes the Action --> "Recheck Request for Change" will actually fix the issues.

## Access Issue
### Issue
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/SAP/sap_change_24.PNG)
### Solution
Make sure that all of your access request have been completed and that you have Change Developer, Change Manager, Change Requester, and Change Tester role.  You can check via the [Diamond System Roles Access Management](http://requestcenter.jvservices.com/RequestCenter/myservices/navigate.do?query=orderform&sid=315&layout=&userid_for_service_search=194587&)



