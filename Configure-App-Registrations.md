## Overview
In the [Request Creation of App Registrations](Request-Creation-of-App-Registrations) step, you created at least one app registration. Your app registrations still need to be configured though. In the following, we walk through the necessary steps to update app registrations using DevOps automation.

### Prerequisites
- You should have received an `ApplicationId` for the App Registration when it was created. If not, you can look it up in the Azure Portal. You'll need to add it to the JSON file described below
- You should have your app registration JSON files present in your repository. These files were added to the repository when it was created.

### Steps

- Create an [App Reg JSON file](#app-registration-json-file) per environment in your repo
- Add your ApplicationId(s) to the JSON file
- Add the other details for your App Registration(s)
- Add the script `Set-AppRegistration.ps1` to your repo
- Make sure your application's build will publish these files as artifacts
- [Create VSTS Release phase/tasks to use these JSON files to make update the App Registration(s)](#create-vsts-tasks)

Note: If you update Required Permissions, after VSTS updates your app registration, you will need to request Admin Consent from Dow Security before the permissions will work.

### App Registration JSON file

This file makes it a bit easier to manage your App Registrations that the manifest file used by Microsoft. The `Set-AppRegistration.ps1` script has been developed to read this file and update the App Registration(s).

``` json
{
    "TenantId": "c3e32f53-cb7f-4809-968d-1cc4ccc785fe",
    "AppRegistrations": [
        {
            "ScriptReferenceName": "",
            "ApplicationId": "",
            "DisplayName": "",
            "IdentifierUri": "",
            "Homepage": "",
            "LogoutUrl": "",
            "PublicClient": false,
            "AllowImplicitFlow": false,
            "ReplyUrls": [],
            "RequiredPermissions": [],
            "AppRoles": []
        }
    ]
}
```
**`TenantId`**
- The Azure AD Tenant ID where the App Registrations should be defined, which normally shouldn't be changed.

**`AppRegistrations`**
- A collection of App Registrations entities. Each entity is similar to the App Registration manifest file, with a few differences to simply things. Some notes:

  **`ScriptReferenceName`** can be used by a script to reference an individual App Registration in the JSON file. It should be unique within the file, but consistent across environments. For example, you might have two app registrations, calling one `"web"` and the other `"api"`, each defined in Dev, Test, and Prod JSON files.
    - Many of the other fields are similar to what's defined in the Azure AD App manifest.

  **`ApplicationId`** is the identifier used by the update script, so it needs to be added prior to running the script.

  **`DisplayName`** should (typically) be in the format:  

  ```
  Dow <your app name>[ - <environment>]
  ```

  For instance, Dev: 
    ```
    Dow Really Cool App - Dev
    ```
  Test: 
    ```
    Dow Really Cool App - Test
    ```
  Production: 
    ```
    Dow Really Cool App
    ```

  **`PublicClient`** **should not be changed** after the App Registration was created. If you need to switch this, it would be best to create a new App Registration.
  
  **`ReplyUrls`** is an array of strings.

  **`RequiredPermissions`**

  - `RequiredPermissions` contains the `DisplayName` of the API, as displayed in the Azure Portal. (Note that the Display Name could be modified by the author of the API, but is easier to read than using the GUIDs like the manifest does.)
  - The `DelegatedPermissions` and `ApplicationPermissions` are the permission `Value`'s, which can be found by hovering over the permission in the Azure Portal.
  - Example `RequiredPermissions` that provides permissions for authentication:

  ``` json
            "RequiredPermissions": [
                {
                    "DisplayName": "Microsoft Graph",
                    "DelegatedPermissions": [
                        "profile",
                        "email",
                        "openid",
                        "Group.Read.All",
                        "User.Read"
                    ],
                    "ApplicationPermissions": []
                },
                {
                    "DisplayName": "Windows Azure Active Directory",
                    "DelegatedPermissions": [
                        "User.Read"
                    ],
                    "ApplicationPermissions": []
                }
            ]
  ```

  **`AppRoles`** are a "flattened" version of what's used in the manifest and do not require GUIDs. Instead the Value should be unique. 
  - GUIDs will be created automatically if the Value doesn't exist. 
  - Just like in the normal manifest, AppRoles are used for User Role Assignment and to define Application Permissions.
  - Note: You can only add AppRoles using this script. You cannot delete them.

  Example of User roles:
  ```json
            "AppRoles": [
                {
                    "AllowedMemberTypes": "User",
                    "Value": "Users",
                    "DisplayName": "Users",
                    "Description": "Normal users of this application"
                },
                {
                    "AllowedMemberTypes": "User",
                    "Value": "Admins",
                    "DisplayName": "Administrators",
                    "Description": "Administrators of this application"
                },
                {
                    "AllowedMemberTypes": "User",
                    "Value": "Partners",
                    "DisplayName": "Partners",
                    "Description": "External B2B users of this application"
                }
            ]
  ```
  Example of Application Permissions:
  ``` json
            "AppRoles": [
                {
                    "AllowedMemberTypes": "Application",
                    "Value":       "PDF.Convert",
                    "DisplayName": "Convert to PDF",
                    "Description": "Allow an application to convert a supported file to PDF format."
                }
            ]
  ```

### Create VSTS Tasks

These tasks require running as a Dow functional account that has been added as an Owner of the App Registartion and the Service Principal. The credentials will be pulled from a Key Vault for security reasons and to ensure it's controlled in a central location.

Due to MFA requirements, these tasks must run on a Dow private VSTS agent.

The private agent doesn't have the Azure AD module installed, and doesn't have the ability to install PowerShell modules, so we will bring it in via a VSTS build artifact instead.

**Configuring VSTS release definition:**

- Add the artifact from the build: Azure AD PowerShell Module
- Create a VSTS release phase that runs on the WindowsDevOps agent
- Add an Azure Key Vault task to the phase (note the values below will be changing soon)
  - **Display Name:** Get AD Account
  - **Azure Subscription:** DWZ-MS-Sandbox-Dev-Test
  - **Key Vault:** KVDevOpsTesting01
  - **Secrets filter:** AzureAdFunctionalAccountId,AzureAdFunctionalAccountPw
- Add a PowerShell task to the phase:
  - **Display Name:** Update App Registrations
  - **Script Path:** Path to your artifact's `Set-AppRegistration.ps1` script
  - **Arguments:** use the params and values:
    - `-JsonFile` (path to your JSON file for this environment) 
    - `-AzureADModulePath` (path to `AzureAD.psd1` from the Azure AD artifact) 
    - `-FunctionalAccountId "$(AzureAdFunctionalAccountId)"` 
    - `-FunctionalAccountPwd "$(AzureAdFunctionalAccountPw)"`