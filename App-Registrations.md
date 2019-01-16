## Overview

At Dow, Azure AD is typically used for authentication purposes. Azure AD is a comprehensive identity and access management solution (SaaS) allowing 
- the authentication of services and users without directly managing accounts in an application
- the definition of application-specific user groups and roles
- Single Sign-on (SSO), etc.

If you have any requirements for authentication or just communication between services, you need to request the creation of one or more app registrations for your solution. 

### How many app registrations does my project need?

The following rules of thumb apply here:
- Each environment should have its dedicated app registration (Dev, Test, Prod, etc.)
- Shareable services should have their dedicated app registrations
- Any project-specific scenarios, such as a second-tier service or Azure Function needs to have dedicated authentication rules, application roles, etc.

---

## Process

1. [Request the Creation of App Registration(s)](#Request-Creation-of-App-Registrations)
1. [Configure any App Registration(s)](#Configure-App-Registrations).<br>
1. Open a Pull Request, request review, approve, and merge. Once merged to `master`, the Azure DevOps pipeline can provision your infrastructure, configure your resources, and deploy code.
1. [Request Admin Consent](App-Registrations#Request-Admin-Consent) for any new App Registration permissions after deployment.


### Request Creation of App Registrations

See the [README](https://github.com/Dow/devops/blob/master/resources/azure-ad-application/README.md) for more details.

### Configure App Registrations

See [here](Configure-App-Registrations) and [here](https://github.com/Dow/devops/blob/master/resources/azure-ad-application/README.md). (These pages need to be merged)

### Request Admin Consent

- Fill out the Service Now request: [Modify Azure AD Authentication for Registered Application](https://dow.service-now.com/nav_to.do?uri=%2Fcom.glideapp.servicecatalog_cat_item_view.do%3Fv%3D1%26sysparm_id%3D484060464f4e0f804c4432718110c73a%26sysparm_link_parent%3Dd2234448d7700200936043d60e6103ef%26sysparm_catalog%3Daeb63a4a4fd45200c93959dd0210c735%26sysparm_catalog_view%3Dcatalog_business_service_catalog).
- In the ticket, explain that the permissions were already added to the app registration, and that you just need an Admin to provide consent by granting permissions.

_The ticket will typically take at least a day to complete, since it's not automated._