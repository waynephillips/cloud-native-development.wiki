Intro
----------
You could use SharePoint as a backend for a simple app. You could use a SharePoint List like a table or database. You can store files in here. You can use it as a simple content management system or Admin website to manage information.  

Links
-------------
 - Graph Explorer https://developer.microsoft.com/en-us/graph/graph-explorer
 - Sharepoint API Docs https://developer.microsoft.com/en-us/graph/docs/api-reference/v1.0/resources/sharepoint

API
====
Site
----
`GET` https://graph.microsoft.com/v1.0/sites/workspaces.bsnconnect.com:/sites/AppFiles_FlexiblePkgAR

Lists
------
### All Lists
`Get` https://graph.microsoft.com/v1.0/sites/workspaces.bsnconnect.com:/sites/AppFiles_FlexiblePkgAR:/lists

### One List by name
`Get` https://graph.microsoft.com/v1.0/sites/workspaces.bsnconnect.com:/sites/AppFiles_FlexiblePkgAR:/lists/Labels Db/items?expand=fields

The Document Libraries (Files/Drives)
--------------------------------------
`GET` https://graph.microsoft.com/v1.0/sites/workspaces.bsnconnect.com:/sites/AppFiles_FlexiblePkgAR:/drives

Filtering (OData)
--------------------
`?$select=id,name`

Relationships and Links/Lookups
--------------------------------

Security and JWT
------------------
`AllSites.Read`



