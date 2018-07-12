## Short cuts
* /n
  * Opens a new window

## Transactions
http://www.easymarketplace.de/transactions.php

* se11
  * Displays table structure
* se16
  * Displays table data
* se16n
  * Displays table data in read only mode (used to view data in TRD)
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


### SAP Solutions Manager
* Go to PXD
* Use SOLAR01 transaction


