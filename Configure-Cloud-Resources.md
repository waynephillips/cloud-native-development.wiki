## Overview

Although the provisioning templates have default configurations and offer options for some customization in the form of input parameters, there is a good chance that a resource needs further custom configurations. These additional project-specific configuration scripts can be written using Powershell and should be stored in a dedicated resource folder within the `PreDeploy` directory. For more information about the repository structure and the files included, refer to [Create Repository with Build Pipeline](Create-Repository-with-Build-Pipeline). You can also check the resource documentation for recommended configurations and Powershell script examples.

### Add Configuration File for Resource
The following steps need to be done only if your resource does not have a configuration script in the repository yet.

1. Create feature branch.
1. Add a folder with a descriptive name, such as `ApiAppService`, for your resource configuration within the `PreDeploy` directory.
1. Add a `.ps1` Powershell script file, such as `ConfigureApiAppService.ps1` within the folder.
1. Reference the resource configuration script within the `PreDeploy.ps1` script so that it gets triggered. It is recommended that you write descriptive logs in your scripts for easier debugging in Azure DevOps. For example:
```` powershell
# Configure ApiAppService
Write-Host "Configuring ApiAppService..."
& "$PSScriptRoot\ApiAppService\ConfigureApiAppService.ps1"
````
5. Write any desired configurations within the resource configuration script. You can find examples of script snippets in the [resource-specific readme files](https://github.com/Dow/devops/blob/master/README.md#resource-library).
1. If you have previously set up an environment (for example, in the Sandbox subscription) for testing configuration scripts, test all scripts by running `LocalTestSandbox.ps1` from your local machine.
1. Once done, create PR and merge changes to master.

#### Recommendations
- If your logic involves many steps, you might want to use functions or even create and call multiple sub-scripts in a similar way to the example above.
- Use available release variables whenever possible for referencing resource name, settings, etc. Release variables in Azure DevOps are environment variables stored at the start of an agent's sessions. Do not forget to explicitly check for null/empty values. For example:
```` powershell
Param(
    [string] $ResourceGroupName = $env:ResourceGroupName,
    [string] $FunctionAppName = $env:FunctionAppName,
    [string] $AppInsightsName = $env:AppInsightsName,
    [string] $KeyVaultName = $env:KeyVaultName,
    [string] $AppRegistrationJsonPath = $env:AppRegistrationJsonPath
)

if(!$ResourceGroupName)
{
	throw "ResourceGroupName is null or empty."
}
if(!$FunctionAppName)
{
	throw "FunctionAppName is null or empty."
}
if(!$AppInsightsName)
{
	throw "AppInsightsName is null or empty."
}
if(!$KeyVaultName)
{
	throw "KeyVaultName is null or empty."
}
if(!$AppRegistrationJsonPath)
{
	throw "AppRegistrationJsonPath is null or empty."
}

...

````