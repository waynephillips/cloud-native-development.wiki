## Steps

There's no specific Service Now request to create DNS subdomain aliases, so you can do the following:

1. Go to the [Service Catalog](https://dow.service-now.com/nav_to.do?uri=%2Fcatalog_business.do%3Fv%3D1%26sysparm_catalog%3Daeb63a4a4fd45200c93959dd0210c735%26sysparm_catalog_view%3Dcatalog_business_service_catalog) in Service Now.
1. Select **Information Technology** > **Network Services** > **IP & DNS Requests**
1. Fill out the form with these values:

   | Field                       |Value            |
   |-----------------------------|-----------------|
   |**Request Type**             | New Static IP Address|
   |**Registration ID**          | N/A|
   |**Request Type**             | New Static IP Address|
   |**Registration ID**          | N/A|
   |**Existing Device**          | N/A|
   |**Gateway Address or Desired IP Address**| 0.0.0.0|
   |**Alias Name, if needed**    | _your-subdomain.dow.com_|
   |**Additional Commments or Details**| Please create an INTERNAL and EXTERNAL dns cname to point _your-subdomain.dow.com_ at _your-appservice-name.azurewebsites.net_.|
1. Add to Cart > Proceed to Checkout > Checkout