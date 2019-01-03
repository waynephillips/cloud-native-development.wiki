## Overview
At Dow, Azure AD is typically used for authentication purposes. Azure AD is a comprehensive identity and access management solution (SaaS) allowing 
- the authentication of services and users without directly managing accounts in an application
- the definition of application-specific user groups and roles
- Single Sign-on (SSO), etc.

If you have any requirements for authentication or just communication between services, you need to request the creation of one or more app registrations for your solution. 

## How many app registrations does my project need?
The following rules of thumb apply here:
- Each environment should have its dedicated app registration (Dev, Test, Prod, etc.)
- Shareable services should have their dedicated app registrations
- Any project-specific scenarios, such as a second-tier service or Azure Function needs to have dedicated authentication rules, application roles, etc.

## Create an App Registration

There are a limited number of Dow employees who can create App Registrations in the Dow Azure AD tenant. The request typically needs to be sent to an Security Solutions Specialist. 

The creation of app registrations is not automated as of today. IaC is nevertheless supported for app registration updates and needs to be implemented after the creation of an app registration to customize it. IaC provides benefits such as version control and consistency for app registrations just like any other infrastructure definitions. More information on how to customize/update an app registration can be found here: [Update App Registration(s)](Update-App-Registrations).

### How to Request an App Registration

When you request an Azure AD Application Registration, include the following details:

* Display Name
* Native (public) vs. Web/API (confidential)
* A unique URL for the application

**Note:** Only the public/confidential option cannot be changed later during an app registration update.

Also, ensure that the app registration is set up as follows:

* The functional account fglmsaz@dow.com is added as an Owner of the App Registration **and** Service Principal
* 'User Assignment Required' is enabled on the Service Principal.

Once the app registration is created, make sure you obtain the Application ID. It will be needed later when customizing/updating the app registration using IaC.