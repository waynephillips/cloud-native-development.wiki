# Infrastructure
Here you will find different features of the infrastructure that is used at the center

## Auth

We leverage Azure Active Directory to handle authentication and identity management. If you are unfamiliar with AAD or concepts of modern authentication, here is an excellent starting point: [https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-authentication-scenarios](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-authentication-scenarios)

See Code Samples [Here](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-code-samples)

## Logging
### .NET Core App Error Logging in Azure

If you have worked with full .NET Frameworks apps, then you are probably familiar with being able to edit the `web.config` and setting `customErrors mode="Off"` for debugging purposes. However, this does not apply to .NET Core applications since they have a different and very generic `web.config` that is generated when the application is deployed to Azure. ASP.NET Core does have a similar error logging feature. The following will show you how to get started.

1. Access the app service resource via [Azure portal](http://portal.azure.com/)
1. Launch Kudu via Sidebar > 'Development Tools' > 'Advanced Tools' > 'Go ->'
1. Select 'Debug console' > 'Powershell' from the top nav bar
1. Navigate to `site\wwwroot` folder. (Either by clicking on the folder links in the top half or by using powershell commands)
1. Verify that the `web.config` lives in this directory (ex. `D:\home\site\wwwroot\`)
1. Create a folder named **logs** via the + (plus sign) button at the top near the current directory name (e.g. `wwwroot`)
   > (Optional) Create a subfolder named **stdout** within the **logs** folder. (full path should be `D:\home\site\wwwroot\logs\stdout`)
1. Edit the `web.config` via the pencil icon next to the file name. (navigate back to `D:home\site\wwwroot` if needed)
1. Lastly, set the following parameter to true `stdoutLogEnabled="true"` as shown in the example below.

   ```xml
   <?xml version="1.0" encoding="utf-8"?>
   <configuration>
       <system.webServer>
           <handlers>
               <add name="aspNetCore" path="*" verb="*" modules="AspNetCoreModule" resourceType="Unspecified" />
           </handlers>
           <aspNetCore processPath="dotnet" arguments=".\Coins.Client.dll" stdoutLogEnabled="true" stdoutLogFile=".\logs\stdout" />
       </system.webServer>
   </configuration>
   ```

This concludes the setup. From personal experience I would allow 5-10 minutes for the settings to take effect. I also noticed that the log files were being saved in `site\wwwroot\logs` and not `site\wwwroot\logs\stdout` as stated in the `web.config` `stdoutLogFile` parameter. If you are not seeing any logs file in either folders, then restarting the app service may help.

For more information please refer to Microsoft's reference on [ASP.NET Core Module configuration](https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/aspnet-core-module?view=aspnetcore-2.1)

## Github

## VSTS Builds and Releases