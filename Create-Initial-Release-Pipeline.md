:warning: **In preview:** Please contact the Platform team for feedback and/or any inconsistencies

----

## Overview

This page provides a guide as to how to create and configure an initial release pipeline.

## Prerequisites
Before start, you should have:
- [Resource Groups](Request-Azure-Resource-Groups)
- [a GitHub repository](Create-Repository-with-Build-Pipeline)
- [a build pipeline](Create-Repository-with-Build-Pipeline) for your project repository
- at least one build with a published artifact originating from your project repository (meaning that your build ran successfully at least once).

In addition to the above points, you should have a good understanding of the [different IaC script components and associated release pipeline structure](IaC-Script-and-Release-Pipeline-Structure) before trying to implement them.

## Steps
### Option 1 - Clone Initial Release Pipeline Draft
Note: If you are trying to implement release pipelines for the first time, it is strongly recommended that you follow the steps in [Option 2](#option-2---build-initial-release-pipeline-from-scratch) to familiarize yourself with the different components and their purposes. 

However, if you already have experience with the standardized pipeline structure, you may want to save some time by doing the following:

1. Clone the [Initial Release Pipeline Draft](https://dow-vsts.visualstudio.com/Market%20Sell/_apps/hub/ms.vss-releaseManagement-web.cd-workflow-hub?definitionId=166&_a=environments-editor-preview) in Azure DevOps
1. Add your project artifact (see [step below](#add-build-artifact))
1. Update the `ProjectArtifactAlias` release variable with your new artifact's alias
1. Run the release pipeline by creating a new release to verify it works
1. [Add Initial Pipeline Tasks - Dev](#5-Add-Initial-Pipeline-Tasks---Dev)
1. Once you configured your first stage in the release pipeline, you may want to [create and configure additional stages (optional)](#6-create-and-configure-additional-stages-optional).

### Option 2 - Build Initial Release Pipeline from Scratch
The creation of an initial release pipeline involves the following major steps:
1. [Create Release Pipeline](#1-create-release-pipeline)
1. [Add Initial Artifacts](#2-Add-Initial-Artifacts)
1. [Add Release Variables](#3-Add-Release-Variables)
1. [Configure Stage - Dev](#4-configure-stage---dev)
1. [Add Initial Pipeline Tasks - Dev](#5-Add-Initial-Pipeline-Tasks---Dev)
1. Once you configured your first stage in the release pipeline, you may want to [create and configure additional stages (optional)](#6-create-and-configure-additional-stages-optional).

## Build Initial Release Pipeline from Scratch
### 1. Create Release Pipeline
1. In Azure DevOps, create a new release pipeline
1. Choose empty job
1. You should have one stage called `Stage 1` by default. Rename it to `Dev`.
1. Set the release pipeline name to the same name as the repository. Use dashes instead of spaces per convention.
1. Save release pipeline.

### 2. Add Initial Artifacts
Initially, the following artifacts need to be added to enable for DevOps automation:
- [Azure AD module artifact](#Add-Azure-AD-Module-as-Artifact) (if the project requires any app registrations)
- Your [build artifact](#Add-Build-Artifact) originating from your GitHub repository.

#### Add Azure AD Module as Artifact
To add the Azure AD module (artifact location and name: `devops-infrastructure-azure\azure-ad-application`) as an artifact to your pipeline, follow the steps described in the [Add Artifact in the Release Pipeline](https://github.com/Dow/development/wiki/Provision-and-Configure-Cloud-Resources#add-artifact-to-release-pipeline) section of the resource configuration documentation.

**Note:** _Make sure you do NOT enable Continuous Deployment for resource artifacts. This is important as backward compatibility cannot be guaranteed._

#### Add Build Artifact
For your build artifact, follow the steps below:
1. Open release pipeline
1. Add new artifact
    1. Click add new artifact
    1. Choose artifact type: build
    1. Point Source to the project's build pipeline
    1. Choose 'Latest with a specific branch with tags' as Default version.
    1. Select master branch
    1. Remove underscore prefix from Source Alias.
![Select Artifact](https://github.com/Dow/development/blob/master/docs/devops/images/initial-release-pipeline/01_select-artifact.PNG)
1. Enable Continuous Deployment
    1. Click on the artifact's Continuous Deployment trigger
    1. Enable Continuous Deployment trigger
    1. Add Build branch filter. Select filter type: `Include`. Select Build branch: `master`
![Select Artifact](https://github.com/Dow/development/blob/master/docs/devops/images/initial-release-pipeline/02_enable-continuous-deployment.PNG)
1. Saves changes.

### 3. Add Release Variables
#### Set Release Variables in the Repository
1. Create a feature branch (if you don't already have one)
1. Review and set the value of any release variable located in the `ReleaseVariables.<environment>.json` files scaffolded earlier during the repository creation. In particular, you need to set:
    - `ResourceGroupLocation` (check location in portal if not sure)
    - `ResourceGroupName` (check name in portal if not sure)
1. Request peer review by creating pull request and merge changes to master branch.

#### Set Release Variables in Azure DevOps
In general, release variables should be stored in the release variable JSON files in your repository. However, there are some release variables that need be defined directly in Azure DevOps. Set the following release variables under the tab `Variables`:

| Name        | Value | Scope | Settable at Release Time |
| ----------- | ----------- | ----------- | ----------- |
| Environment | Dev         | Dev | No |
| RunProvisionPhase | False | Release | Yes |
| PathToAzureAdModule| $(System.DefaultWorkingDirectory)/azure-ad-application/azure-ad-application/module/AzureAD.psd1 | Release | No |
| AppRegistrationJsonPath | $(System.DefaultWorkingDirectory)/`<build-artifact-name>`/Deploy/AppRegistrations/AppRegistrations.$(Environment).json | Release | No |

### 4. Configure Stage - Dev

#### Configure Stage
1. Click on the stage stamp. Stage `Dev` is going to be your first environment in the pipeline
1. Choose the project's development team as stage owner.

#### Configure Pre-deployment Conditions
1. Click on the stage's Pre-deployment conditions
1. Under 'Deployment queue settings', select `Deploy latest and cancel others`.

#### Configure Post-deployment Conditions
No post-deployment conditions need to be enabled in `Dev`.

Additional stages should not be added at this point yet. Before adding other stages, it is recommended that you add the necessary deployment tasks, as described in the next section. After that, you can clone your Dev stage to create additional ones without the need to define the same tasks multiple times.

### 5. Add Initial Pipeline Tasks - Dev
The initial pipeline is configured step by step below based on the [recommended release pipeline structure](IaC-Script-and-Release-Pipeline-Structure#release-pipeline-structure-recommended).

#### Add Phases
1. You should have an agent job by default. Rename it to `Provision`. Select `Hosted VS2017` as the agent pool. Select `Custom condition using variable expressions` under 'Additional Options' -> 'Run this job'. Add the following custom condition for running the phase: `and(succeeded(), eq(variables['RunProvisionPhase'], 'true'))`. This allows that the `Provision` phase runs only if the `RunProvisionPhase` release variable is set to true when creating a new release.
1. Add an additional agent job. Name it `Update Azure AD App Registrations (private agent)`. Select `WindowsDevOps` as the agent pool
1. Add next agent job. Name it `Pre-Deploy`. Select `Hosted VS2017` as the agent pool
1. Add next agent job. Name it `Deploy`. Use `Hosted VS2017` as the agent pool
1. Add a `Post-Deploy` agent job (optional).

#### Add Initial Tasks

##### Provision
In the `Provision` phase, add a new PowerShell task. Name it `Import Release Variables`. Point the script path to `SetReleaseVariables.ps1` in your project's build artifact. Additional tasks will be added later when implementing cloud resources.

##### Update Azure AD App Registrations (private agent)
1. Clone the `Import Release Variables` task from the `Provision` phase and drag the copied task to the `Update Azure AD App Registrations (private agent)` phase. Name it `Import release variables`
1. As a second step, add an Azure Key Vault task. Name it `Get Functional Account Credentials`. Apply the following settings:
    - Subscription: DWZ-MS-Corp-01
    - Key Vault: kvdowmsdevops01
    - Secrets filter: `AzureAdFunctionalAccountId, AzureAdFunctionalAccountPw`
1. Add PowerShell task named 'Update App Registrations'. Set the following:
    - Script path: `$(System.DefaultWorkingDirectory)/azure-ad-application/azure-ad-application/Set-AppRegistration.ps1`
    - Arguments: `-JsonFile "$(AppRegistrationJsonPath)" -FunctionalAccountId $(AzureAdFunctionalAccountId) -FunctionalAccountPwd $(AzureAdFunctionalAccountPw)`
1. Add Azure PowerShell task named 'PreDeploy: Set Application Key in App Settings'. Apply the following settings:
    - Subscription: DWZ-MS-Corp-01
    - Script path: `$(System.DefaultWorkingDirectory)/<build-artifact-name>/Deploy/PreDeploy/PreDeploy-SetApplicationKey.ps1`
    - Script arguments: `-FunctionalAccountId "$(AzureAdFunctionalAccountId)" -FunctionalAccountPwd "$(AzureAdFunctionalAccountPw)" -AppRegistrationJsonPath "$(AppRegistrationJsonPath)" -AzureAdModule "$(PathToAzureAdModule)"`
    - Azure PowerShell version: 'Latest installed version'.

##### Pre-Deploy
1. Clone the `Import Release Variables` task from the `Provision` phase and drag the copied task to the `Pre-Deploy` phase. Name it `Import release variables`
1. Add a second task of type Azure PowerShell. Name it `Run Pre-deploy Script`. Apply the following settings:
    - Subscription: DWZ-MS-Corp-01
    - Script path pointing to the `PreDeploy.ps1` script in your build artifact
    - Azure PowerShell version pointing to the release variable `AzureRmVersion`: `$(AzureRmVersion)`.

##### Deploy
Clone the `Import Release Variables` task from the `Provision` phase and drag the copied task to the `Deploy` phase. Name it `Import release variables`. Additional tasks will be added later when implementing cloud resources.

##### Post-Deploy (optional)
Clone the `Import Release Variables` task from the `Provision` phase and drag the copied task to the `Post-Deploy` phase.  Name it `Import release variables`. Additional tasks will be added later when implementing cloud resources.

### 6. Create and Configure Additional Stages (optional)
After you configured the initial pipeline for the stage Dev, you may want to create additional stages such as Test or Prod in your release pipeline. The easiest way to implement them is to clone the existing Dev stage and make some adjustments. This approach is generally recommended whenever a desired stage strongly resembles an already existing one.

All stages should come in sequential order one after another (Dev -> Test -> Prod), as recommended here: [IaC Script and Release Pipeline Structure](IaC-Script-and-Release-Pipeline-Structure#stages).

The following two sections provide a summary of the attributes that you need to set in order to have a standardized release pipeline.

#### Test

* **Environment Name:** Test (Do not forget to add release variable `Environment` with value `Test` and scope `Test`)
* **Environment Owner:** Lead developer or Architecture Specialist (AS) on the project  

* **Pre-deployment conditions:** 
  * Pre-deployment approvers: Development team
  * Deployment queue settings: Deploy latest and cancel others
* **Post-deployment conditions:** 
  * Post-deployment approvers: Lead developer or Architecture Specialist (AS) on the project
 
#### Production

* **Environment Name:** Prod (Do not forget to add release variable `Environment` with value `Prod` and scope `Prod`)
* **Environment Owner:** Platform team (Azure DevOps group: `CDMC - DevOps`)

* **Pre-deployment conditions:** 
  * Pre-deployment approvers: Platform team (Azure DevOps group: `CDMC - DevOps`)
  * Deployment queue settings: Deploy latest and cancel others
* **Post-deployment conditions:** None

After creating all stages, your pipeline should look like the one illustrated in [DevOps Overview - More an Approval Steps](https://github.com/Dow/development/blob/master/docs/devops/overview.md#more-on-approval-steps).
	