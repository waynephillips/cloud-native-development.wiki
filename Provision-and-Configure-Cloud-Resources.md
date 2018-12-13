_Will be a new page with more steps. Rename as appropriate. This should explain the approach to build out the release pipeline, and can link to individual resource types._
Start implementing your individual resources. You may want to perform these steps as independent pull requests.

## Overview
This page describes the necessary steps to take to provision and configure cloud resources using Infrastructure as Code (IaC). The steps described below should be applied to each cloud resource that needs to be part of the overall cloud architecture for a solution.

You can also find further references to the cloud resources currently supported in the Resource Library in the ??? section.

## Prerequisites
### DevOps and IaC Concept Overview
It is essential that you understand the high-level DevOps and IaC concepts before trying to implement them. Please check out the [DevOps Overview](https://github.com/Dow/development/blob/devops-docs/docs/devops/overview.md#devops) documentation if you haven't done so.

### Recommended Repository and Release Pipeline Structures
The steps below assume that you created the repository and release pipeline structures described in the [Create Repository with Build Pipeline](Create-Repository-with-Build-Pipeline) and [Create Initial Release Pipeline](vsts-application-release) steps.

## Provision a Cloud Resource
Please check the following template details in the resource's documentation before implementing the necessary provisioning steps:
- Template type: Azure ARM file (JSON) or Azure Powershell
- Required and optional parameters.
 
### Add Artifact to Release Definition
1. Open release definition
1. Add new artifact
    1. Click add new artifact
    1. Choose artifact type: build
    1. Select the type of cloud resource you want to provision under the `devops-infrastructure-azure` repository
    1. Choose Specific version as Default version. This is important as backward compatibility cannot be guaranteed for IaC templates.
    1. Choose latest available version
    1. Remove underscore from default artifact name.
    1. Click save
![Select Artifact](https://github.com/Dow/development/blob/devops-docs/docs/devops/images/iac-provision-steps/01_select-artifact.PNG)

**Note:** _Do NOT enable Continuous Deployment for resource artifacts. This is important as backward compatibility cannot be guaranteed for IaC templates._

### Add an Azure ARM Provisioning Task to Release Pipeline
1. Go to Tasks tab and choose the desired stage.
1. Within the Provision phase, add a new Azure Powershell or Azure Resource Group Deployment task. Please refer to resource's documentation to see which task type to choose.
1. 

### Add an Azure Powershell Provisioning Task to Release Pipeline
1. Go to Tasks tab and choose the desired stage.
1. Within the Provision phase, add a new Azure Powershell or Azure Resource Group Deployment task. Please refer to resource's documentation to see which task type to choose.
1. 

Wire up necessary resources in release
define input variables if possible in repo
- save release definition, create and run release

## Configure a Cloud Resource
- Add directory for resource, create config script
- Refer to resource-specific doc for configuration examples


---

## Q&A

### asd

### asd