# Adding a dow.com subdomain to your App Service

In production you will likely want to use a custom domain name for user facing applications. Below is the process to configure a custom *.dow.com subdomain secured with an SSL certificate.

Note: You cannot use ***.intranet.dow.com** because that domain is not published externally, so Azure App Services won't allow you to use it.

## 1. Request subdomain

1. Go to the Service Now Service Portal: https://dow.service-now.com/sp
1. In the search box, find **IP & DNS Requests**
1. Make sure to add the following to the form:
    - **Request Type:** New Static IP Address
    - **Registration ID:** n/a
    - **Existing Device:** n/a
    - **Gateway Address or Desired IP Address:** 0.0.0.0
    - **Alias Name, if needed:** _your-subdomain_.dow.com
    - **Additional Comments or Details:** <br>
    Please create an INTERNAL and EXTERNAL dns CNAME to point _your-subdomain_.dow.com at _your-app-service-name_.azurewebsites.net.
1. Add to cart, proceed to checkout, checkout

## 2. Update App Service configuration

_**Note:** You cannot continue with the steps below until after the DNS CNAME was created successfully through the Service Now request above._

DevOps provisioning parameter

-or-

Follow Microsoft documentation to manually add a custom domain name

## 3. Add SSL certificate

Manual process