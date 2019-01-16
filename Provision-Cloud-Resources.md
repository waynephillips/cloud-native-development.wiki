## Overview

By now, you should understand the [concept of DevOps](https://github.com/Dow/development/blob/master/docs/devops/overview.md#devops) we are using in the Digital Marketplace Center.

Automation through DevOps can be accomplished in many ways. Below is the standardized approach the Digital Marketplace Centers should be using for platform provisioning, configuration, and deployment.

## Prerequisites

- You've already [created the repository](Create-Repository-with-Build-Pipeline) and [created the release pipeline](Create-Initial-Release-Pipeline) and have a good understanding of the [IaC Script and Release Pipeline Structure](IaC-Script-and-Release-Pipeline-Structure).
- You've already defined the following variables in your JSON release variable configuration (`\deploy\ReleaseVariables\Json`):
    - `ResourceGroupName`
    - `ResourceGroupLocation`

## Provision a Cloud Resource

It is recommended that you first provision the cloud resources in a Sandbox environment following the steps in this section and then write any necessary configuration scripts described in [Configure a Cloud Resource](Configure-Cloud-Resources). By doing so, you can quickly test your configuration scripts locally before merging them to the repository and you will likely need to spend much less time with debugging in Azure DevOps.

### Preparation Steps
Please check the following template details in the resource's documentation before starting with the provisioning steps:
- Any required dependencies
- Template type: Azure ARM file (JSON) or Azure Powershell
- Required and optional parameters.

Resource documentations can be found in the `dow/devops` repository within the `resources` folder. A list of the supported services can be found [here](https://github.com/Dow/devops/blob/master/README.md#resource-library).

### Add Release Variables
Add any necessary template variables to the appropriate release variable JSON file in your repository. The release variable JSON files can be found under `deploy\ReleaseVariables\Json`. For more information about the repository structure and the files included, refer to [Create Repository with Build Pipeline](Create-Repository-with-Build-Pipeline).

Once you added the required release variables in the repository, create a PR and merge the changes to master.

### Add Artifact to Release Definition
1. Open release definition
1. Add new artifact
    1. Click add new artifact
    1. Choose artifact type: build
    1. Select the type of cloud resource you want to provision under `devops-infrastructure-azure`
    1. Choose Specific version as Default version. This is important as backward compatibility cannot be guaranteed for IaC templates.
    1. Choose latest available version
    1. Remove underscore from default artifact name.
    1. Click save
![Select Artifact](https://github.com/Dow/development/blob/master/docs/devops/images/iac-provision-steps/01_select-artifact.PNG)

**Note:** _Do NOT enable Continuous Deployment for resource artifacts. This is important as backward compatibility cannot be guaranteed for IaC templates._

### Add Provisioning Task to Release Pipeline
#### Azure ARM Template
1. Go to Tasks tab and choose the targeted stage.
1. In the Provision phase, add a new Azure Resource Group Deployment task. Give it a meaningful name, such as `Provision <resource-name>`.
1. Select the targeted Azure subscription. Use `DWZ-MS-Corp-01` for Dev, Test and Prod environments; select `DWZ-MS-Sandbox-Dev-Test` for a Sandbox environment.
1. Add environment variable reference `$(ResourceGroupName)` as the Resource Group name.
1. Add environment variable reference `$(ResourceGroupLocation)` as the deployment location.
1. Define the path of the targeted ARM template.
1. Wire up any required/optional template arguments in the `Override template variables` section. Use the release variables previously saved in the repository's release variable JSON file(s) wherever possible.
1. Choose deployment mode `Incremental`.
1. Save changes in release definition
1. Create (run) new release.

#### Azure Powershell Template
1. Go to Tasks tab and choose the targeted stage.
1. In the Provision phase, add a new Azure Resource Group Deployment task. Give it a meaningful name, such as `Provision <resource-name>`.
1. Select the targeted Azure subscription. Use `DWZ-MS-Corp-01` for Dev, Test and Prod environments; select `DWZ-MS-Sandbox-Dev-Test` for a Sandbox environment.
1. Add environment variable reference `$(ResourceGroupName)` as the Resource Group name.
1. Add environment variable reference `$(ResourceGroupLocation)` as the deployment location.
1. Define the path of the targeted ARM template.
1. In the `Script Arguments` section, wire up any script arguments that must be passed in to the script explicitly. Any other arguments that were set as release variables in the release variable JSON file(s) don't need to be defined here as long as the script references them with the correct names.

**Note:** _Secure strings such as SQL connection strings must always be wired up explicitly as they are not stored as environment variables on the agent for security reasons._
1. Select `6.4.0` as the preferred Azure Powershell version
1. Save changes in release definition
1. Create (run) new release.

## Configure a Cloud Resource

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
5. Write any desired configurations within the resource configuration script.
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