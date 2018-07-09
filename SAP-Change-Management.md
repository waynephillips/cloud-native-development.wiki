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
  * **Sold-To Party:** Click the search box and then do an open search.  Select 113, The Dow Chemical Company.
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

* In the Change Planning section, change the Approval Procedure to "Change Request Approval Procedure"
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/sap/sap_change_11.PNG)

* Under "Actions" click "Release for Approval". Save the changes
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/sap/sap_change_12.PNG)
 
* Scroll down to the Implementation Data
* Click the search box next to the Change Cycle/Phase.  Select WAVE2018 Support
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/sap/sap_change_13.PNG)

* Scroll down to Scope
  * Select "Normal Change ZMMJ" as the transaction type title.
  * Click the search button in the configuration item.
  * Search on VRX and select VRX 0020268915 500. _This might change for next year_
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/sap/sap_change_14.PNG)

* Scroll down to Approval
  * Select Approved for the Activity
  * Enter in approval comments
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/sap/sap_change_15.PNG)

* Save changes
* Under Action select "Release for Development"

