## Overview

This page provides a detailed overview of a standardized IaC repository and release pipeline structure that is recommended to be followed in each project. 

A typical release pipeline consists of the following stages: Dev, Test, Prod. Within each of these stages, release steps (Azure DevOps tasks) tend to be identical. Even when looking at different projects on a broader scale, release pipelines essentially consist of the same steps. In the following, we describe a recommended, standardized repository and pipeline structure. This standardization can help you ensure easier maintenance and a high level of consistency across multiple stages and projects.

## IaC Directory and File Structure

The scaffolded file and folder structure consists of the following components:
```
repo
|   ...
└───deploy
    └───AppRegistrations
    |       AppRegistrations.dev.json
    |       AppRegistrations.test.json
    |       AppRegistrations.prod.json
    └───Dependencies
    └───PreDeploy
    |   └───<cloud-service-01>
    |   |       Configure<cloud-service-01>.ps1
    |   └───<cloud-service-02>
    |           Configure<cloud-service-02>.ps1
    |   ...
    |       PreDeploy.ps1
    |       Predeploy_SetApplicationKey.ps1
    └───PostDeploy
    |   └───<post-deploy-step-01>
    |   |       <post-deploy-step-01>.ps1
    |   └───<post-deploy-step-02>
    |   |       <post-deploy-step-02>.ps1
    |   └───PostDeploy.ps1
    └───ReleaseVariables
    |   └───Json
    |           ReleaseVariables.all.json
    |           ReleaseVariables.dev.json
    |           ReleaseVariables.prod.json
    |           ReleaseVariables.test.json
    |   SetReleaseVariables.ps1
    └───LocalTestSandbox.ps1
```
The following sections provide more details on the different components.
### App Registrations
The `AppRegistrations` directory includes JSON files for Dev, Test, Prod by default. The files are used to configure and provide details about the app registrations associated with the project. These files serve as reference files for app registration updates. When scaffolding the IaC file structure, these files do not include any particular app registrations.

In [App Registrations](App-Registrations) you can find more information about how to create and configure app registrations.

### Dependencies
The `Dependencies` directory is empty after scaffolding. It is a folder where any IaC-related dependencies should be stored. For example, you might want to store the Entity Framework global shared library file (ef.dll) for automated SQL database migrations at this location.
### PreDeploy Folder
#### Configuration Scripts
The `PreDeploy` directory is intended to include all configuration scripts for cloud resources used in a project. The scaffolded configuration scripts are organized in sub-directories, such as `WebAppService`, `ApiAppService`, `AppInsights`, `FunctionApp`, etc.
#### PreDeploy.ps1
`PreDeploy.ps1` serves as an orchestration script that calls all configuration scripts in a synchronous manner. This script also serves as a single entry point for the release pipeline in Azure DevOps that will be created and configured in a later step.
#### PreDeploy-SetApplicationKey.ps1
The `PreDeploy-SetApplicationKey.ps1` script generates a new app registration key, if needed, and stores the key in an app service as an app setting. This script needs to be separate from PreDeploy.ps1 as it can run only on a private agent using a functional account.
### PostDeploy Folder
In the `PostDeploy` directory, any scripts should be included that need to run after any code and database deployments (see [Release Pipeline Structure (recommended)](#release-pipeline-structure-recommended) section for more details). This folder with the associated pipeline phase is typically not used and can be deleted.
#### PostDeploy.ps1
An orchestration script serving as a single entry point in the release pipeline.
### Release Variables
#### Json Directory
The `Json` directory includes JSON files that list the release variables set as environment variables at the start of an agent's session. The folder contains JSON files associated with each stage as well as a stage-agnostic release variable file named `ReleaseVariables.all.json`. Most release variables should be added in one of these files instead of directly storing them in Azure DevOps for the sake of version control and due to some Azure-DevOps limitations. Exceptions include: Database connection strings, credentials, release variables listed in [Create Initial Release Pipeline - Add Release Variables](Create-Initial-Release-Pipeline#3-add-release-variables).
#### SetReleaseVariables.ps1
The `SetReleaseVariables.ps1` is a script that is used in Azure DevOps to set the release variables as environment variables at the start of an agent's session.
### LocalTestSandbox.ps1
`LocalTestSandbox.ps1` is an orchestration script that is used for local development and testing of scripts residing within the `Deploy` folder or its sub-folders.

## Release Pipeline Structure (recommended)

### Stages
The [DevOps Overview](https://github.com/Dow/development/blob/master/docs/devops/overview.md#environments) provides an overview of the different stages typically used in projects.

In general, all stages should be chained, the next following the previous one. An exception here is a Sandbox environment that you might want to add for locally testing configuration scripts during the implementation of cloud resources. The following Azure DevOps screenshot illustrates all standard environments:
![Environments Dev, Test, Prod, Sandbox](https://github.com/Dow/development/blob/master/docs/devops/images/IaC-Script-and-Release-Pipeline-Structure/Environments.PNG)

### Stage Phases and Tasks
Within a stage, it is recommended to have the following main phases:
1. `Provision`
1. `Update Azure AD App Registrations (private agent)`
1. `Pre-Deploy`
1. `Deploy`
1. `Post-Deploy` (optional)

#### Provision
In the `Provision` phase, cloud resources get provisioned using the IaC templates from the Resource Library. These templates are available as artifacts and need to be added to your release pipeline prior to usage. For each cloud resource, there should be a dedicated provisioning step (task) within the `Provision` phase. A typical workflow in this phase include the following steps:
1. Import release variables (using `SetReleaseVariables.ps1`)
1. Provision resources individually
#### Update Azure AD App Registrations (private agent)
In the `Update Azure AD App Registrations (private agent)` phase, the `PreDeploy-SetApplicationKey.ps1` should be wired up to configure/update any app registration keys. For this phase, a private agent pool must be used with static IP addresses. A typical workflow in this phase consists of the following steps:
1. Import release variables (using `SetReleaseVariables.ps1`)
1. Get functional account credentials
1. Update app registrations (using `Set-AppRegistration.ps1` from the Resource Library)
1. Set application key in app settings (using `PreDeploy-SetApplicationKey.ps1`)
#### Pre-Deploy
The `Pre-Deploy` phase should include a PowerShell task that points to the `PreDeploy.ps1` orchestration script. In this phase, all IaC configurations are applied.
1. Import release variables (using `SetReleaseVariables.ps1`)
1. Run Pre-Deploy Script (`Predeploy.ps1`)
#### Deploy
The deploy phase should include any steps to deploy the actual application code to different resources. In addition, database deployments should occur in this section. A typical workflow in this phase include the following steps:
1. Import release variables (using `SetReleaseVariables.ps1`)
1. Stop all resources
1. Deploy database updates
1. Deploy application code to resources
1. Start all resources
#### Post-Deploy (optional)
A `Post-Deploy` phase can be optionally added for any tasks that must run after all deployments.