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

For more details, see the [README](https://github.com/Dow/devops/blob/master/resources/azure-ad-application/README.md), which should be merged with [this wiki page](Configure-App-Registrations).