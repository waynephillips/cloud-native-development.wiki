## Overview
In the [Request Creation of App Registrations](Request-Creation-of-App-Registrations) step, you created at least one app registration. Your app registrations still need to be configured though. In the following, we walk through the necessary steps to update app registrations using DevOps automation.

### Prerequisites
- You should have received an `ApplicationId` for the App Registration [when it was created](Request-Creation-of-App-Registrations). If not, you can look it up in the Azure Portal
- You should have your app registration JSON files present in your repository. These files were automatically added to the repository [when it was created](Create-Repository-with-Build-Pipeline)
- You should have set up your [initial release pipeline](Create-Initial-Release-Pipeline).

### Configure/Update an App Registration

#### Configure App Registrations
Follow the steps below for each of your app registrations:
1. Open the `AppRegistrations.<environment>.json` file for the targeted environment
1. If you don't already have the app registration present in your JSON file: Depending on whether you need to configure a web/api or native app registration, add the appropriate app registration JSON object template from the [App Registration JSON File](#App-Registration-JSON-File) section to the JSON array `AppRegistrations`
1. Provide the app registration with a meaningful `ScriptReferenceName`. Add your `ApplicationId` that you received after creating the app registration
1. Configure any other details of the app registration object based described in more detail in the [App Registration JSON File](#App-Registration-JSON-File) section

#### Release App Registrations Updates
After you are done with all modifications:
1. Push your changes and create a pull request (PR)
1. Merge changes to master
1. If the [initial release pipeline](Create-Initial-Release-Pipeline) has been set up in the correct way, the updates will eventually deploy to Dev automatically by means of Continuous Deployment. Depending on which environment you made the changes for, you might want to get the updates through the whole release pipeline (Dev -> Test -> Prod).

#### Request Admin Consent
Whenever you update Required Permissions, after Azure DevOps updates your app registration(s), you will need to request Admin Consent from Dow Security before the permissions will work.

### App Registration JSON File

The `AppRegistrations.<environment>.json` file make it easier to manage your App Registrations than the manifest file used by Microsoft. The app registration files are eventually read by the `Set-AppRegistration.ps1` script in the release pipeline, as set up earlier in [Create Initial Release Pipeline](Create-Initial-Release-Pipeline).

The JSON file has the following structure:
````json
{
    "TenantId": "c3e32f53-cb7f-4809-968d-1cc4ccc785fe",
    "AppRegistrations": [

    ]
}
````
**`TenantId`**
- The Azure AD Tenant ID where the App Registrations should be defined, which normally shouldn't be changed.

**`AppRegistrations`**
- A collection (array) of App Registrations entities. As we will see shortly, each entity type's schema is similar to the App Registration manifest file, with a few differences to simplify things.

#### App Registration Types

Depending on your needs, you can choose between two basic types of app registrations: 
- [Web/API](#webapi-app-registration)
- [Native](#Native-App-Registration)

Please refer to the official Microsoft documentation for more details on the differences between the two types.

The JSON fields used for the two app registration types are fairly different. In the following two sections, we discuss the different fields of the two JSON object types and provide examples as to how to configure your app registrations.

##### Web/API App Registration Entity
The basic schema of a Web/API app registration entity looks like the following:
``` json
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
```
Where:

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

##### Native App Registration Entity
The basic schema of a Native app registration entity looks like the following:
````json
        {
            "ScriptReferenceName": "native",
            "ApplicationId": "",
            "DisplayName": "",
            "IdentifierUri": null,
            "Homepage": null,
            "LogoutUrl": null,
            "PublicClient": true,
            "AllowImplicitFlow": false,
            "ReplyUrls": [],
            "RequiredPermissions": []
        }
````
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