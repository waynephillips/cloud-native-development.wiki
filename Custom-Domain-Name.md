# Adding a dow.com subdomain to your App Service

In production you will likely want to use a custom domain name for user facing applications. Below is the process to configure a custom *.dow.com subdomain secured with an SSL certificate.

Note: You cannot use ***.intranet.dow.com** because that domain is not published externally, so Azure App Services won't allow you to use it.

## 1. Request subdomain

1. Go to the Service Now Service Portal: https://dow.service-now.com/sp
1. In the search box, find **IP & DNS Requests** 
   - Or drill down to it by going to **Order Services** > **Information Technology** > **Network Services** > **IP & DNS Requests**
1. Fill out the form with these values:

   | Field                       |Value            |
   |-----------------------------|-----------------|
   |**Request Type**             | New Static IP Address|
   |**Registration ID**          | N/A|
   |**Existing Device**          | N/A|
   |**Gateway Address or Desired IP Address**| 0.0.0.0|
   |**Alias Name, if needed**    | _your-subdomain.dow.com_|
   |**Additional Commments or Details**| Please create an INTERNAL and EXTERNAL dns cname to point _your-subdomain.dow.com_ at _your-appservice-name.azurewebsites.net_.|
1. Add to cart, proceed to checkout, checkout

## 2. Update App Service configuration

_**Note:** You cannot continue with the steps below until after the DNS CNAME was created successfully through the Service Now request above._

The custom domain should be setup through the Release pipeline.

- Add the custom domain name to the `-appServiceCustomDomain` parameter, ideally through an environment variable pulled from your repository.
- Run the Release to deploy to the desired environment, with `ProvisionInfrastructure` set to `True`

_A Platform team member can also edit the Custom Domain manually through the Portal, but it's not recommended unless the Release pipeline is also adjusted as noted above._

## 3. Add SSL certificate

_You will need the ***.dow.com** wildcard certificate and the associated password prior to performing these steps. Please work with the Platform Team or your Security Solution Specialist to perform this step._

You will use the Azure Portal to add the SSL certificate.

1. Open the Portal and browse to the App Service
1. Under the **SSL Settings** blade:
   1. Add Private Certificate, uploading the cert and specifying the password.
   1. Add an SSL Binding for the new cert and the custom domain hostname. SSL Type can typically be `SNI SSL` to support modern browsers and operating systems. Otherwise we will need a custom IP address.
   1. Ensure that **HTTPS Only** is On.