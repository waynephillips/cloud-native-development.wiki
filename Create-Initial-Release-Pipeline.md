## Overview

This page provides a guide as to how to create and configure an initial release pipeline.

## Prerequisites
Before start, you should have:
- a GitHub project repository
- an initial set of scaffolded IaC scripts
- a build definition
- at least one build with a published artifact (meaning that your build ran successfully at least once).

In addition to the above points, you should have a good understanding of the [different IaC script components and associated release pipeline structure](IaC-Script-and-Release-Pipeline-Structure) before trying to implement them.

## Steps
The creation of an initial release pipeline involves the following major steps:
1. [Create Release Definition](#1-create-release-definition)
1. [Add Initial Artifacts](#2-Add-Initial-Artifacts)
1. [Add Release Variables](#3-Add-Release-Variables)
1. [Configure Stage - Dev](#4-configure-stage---dev)
1. [Add Initial Pipeline Tasks - Dev](#5-Add-Initial-Pipeline-Tasks---Dev)
1. [Create and Configure Additional Stages](#6-Create-and-Configure-Additional-Stages).

### 1. Create Release Definition
1. In Azure DevOps, create a new release definition
1. Choose empty job
1. Save release definition. Set the release definition name to the same name as the repository (default). Use dashes instead of spaces per convention.

### 2. Add Initial Artifacts
Initially, the following artifacts need to be added to enable for DevOps automation:
- Azure AD module artifact (if the project includes any app registrations)
- Your build artifact published from your GitHub repository.

#### Add Azure AD Module as Artifact
For adding the Azure AD module as an artifact, follow the steps described in the [Add Artifact in the Release Definition](https://github.com/Dow/development/wiki/Provision-and-Configure-Cloud-Resources#add-artifact-to-release-definition) section of the resource configuration documentation.

**Note:** _Make sure you do NOT enable Continuous Deployment for resource artifacts. This is important as backward compatibility cannot be guaranteed._

#### Add Build Artifact
For your build artifact, follow the steps below:
1. Open release definition
1. Add new artifact
    1. Click add new artifact
    1. Choose artifact type: build
    1. Select the type of cloud resource you want to provision under `devops-infrastructure-azure`
    1. Choose Latest with a specific branch with tags as Default version.
    1. Select master branch
    1. Remove underscore from default artifact name.
![Select Artifact](https://github.com/Dow/development/blob/edit-devops-doc/docs/devops/images/initial-release-pipeline/01_select-artifact.PNG)
1. Enable Continuous Deployment
    1. Click Continuous Deployment trigger
    1. Enable Continuous Deployment trigger
    1. Add Build branch filter
    1. Select filter type: `Include`. Select Build branch: `master`.
![Select Artifact](https://github.com/Dow/development/blob/edit-devops-doc/docs/devops/images/initial-release-pipeline/02_enable-continuous-deployment.PNG)
1. Click save.

### 3. Add Release Variables
In general, release variables should be stored in the release variable JSON files in your repository. However, there are some release variables that must be stored directly in Azure DevOps. Define the following release variables under the tab `Variables`:
| Name          | Value         | Scope |Settable at release time |
| ------------- |:-------------:| -----:|------------------------:|
| col 3 is      | right-aligned | $1600 |                         |
| col 2 is      | centered      |   $12 |                         |
| zebra stripes | are neat      |    $1 |                         |
- **Name:** Environment, **Value:** Dev, **Scope:** Dev, **Settable at release time:** No
- **Name:** RunProvisionPhase, **Value:** False, **Scope:** Release, **Settable at release time:** Yes.

### 4. Configure Stage - Dev

#### Configure Stage
1. Click on the stage stamp
1. Name your initially created stage as Dev. This is going to be your first environment in the pipeline
1. Set the stage owner to the project's developer team.

#### Configure Pre-deployment Conditions
1. Click on the stage's Pre-deployment conditions
1. Under Deployment queue settings, select `Deploy latest and cancel others`.

#### Configure Post-deployment Conditions
1. Click on the stage's Post-deployment conditions
1. Enable post-deployment approvals
1. Add the developer team as approval.

Additional stages should not be added at this point yet. Before adding other stages, it is recommended that you add the necessary release steps (tasks), as described in the next section. Then, you can clone your Dev stage to create additional ones without the need to define the same release tasks multiple times.

### 5. Add Initial Pipeline Tasks - Dev
The initial pipeline is configured step by step below based on the [recommended release pipeline concept](IaC-Script-and-Release-Pipeline-Structure#release-pipeline-structure-recommended).

#### Add Phases
1. You should have an agent job by default. Rename it to `Provision`. Select `Hosted VS2017` as the agent pool. Add the following custom condition for running the phase: `and(succeeded(), eq(variables['RunProvisionPhase'], 'true'))`. This allows that the `Provision` phase runs only when the `RunProvisionPhase` release variable is set to true when creating a new release.
1. Add an addition agent job. Name it `Pre-Deploy`. Select `Hosted VS2017` as the agent pool
1. Add next agent job. Name it `Update Azure AD App Registrations (private agent)`. Select `WindowsDevOps` as the agent pool
1. Add next agent job. Name it `Deploy`
1. Add a `Post-Deploy` agent job (optional).

#### Add Initial Tasks

##### Pre-Deploy
1. In the `Pre-Deploy` phase, add a new Azure PowerShell task
1. Select subscription DWZ-MS-Corp-01
1. Select the script path by pointing to the `PreDeploy.ps1` script in your build artifact
1. Specify the Azure PowerShell version by pointing to the release variable `AzureRmVersion`: `$(AzureRmVersion)`. This release variable should be present in `ReleaseVariables.all.json`.

##### Update Azure AD App Registrations (private agent)

##### Deploy

##### Post-Deploy

### 6. Create and Configure Additional Stages
After you configured the initial pipeline for the stage Dev, you may want to create additional stages such as Test or Prod in your release pipeline. The easiest way to implement them is to clone the existing Dev stage and make some adjustments. This approach is generally recommended whenever a desired stage strongly resembles an already existing one.

All stages should be chained, as recommended here in [IaC Script and Release Pipeline Structure](IaC-Script-and-Release-Pipeline-Structure#stages).

The following two sections provide a summary of the attributes that you need to set in order to have a standardized release pipeline.

#### Test

* **Environment Name:** Test
* **Environment Owner:** lead developer or Architecture Specialist (AS) on the project  

* **Pre-deployment conditions:** Trigger: Manual Only
* **Post-deployment conditions:** 
  * (optional) Enable post-deployment approvals, and set to: the current dev team, Architect Specialist, or Product Owner
* **Tasks:** 
  * *Should exist already after cloning from Dev*
  * Adjust task config, for example resource names. 
  * Add condition for master branch on Agent Phase:
    
     `and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/master'))`
* **Variables:** Depends on the project. Make any necessary adjustments from cloned values. 
 
#### Production

Go back to the Pipeline. Clone Test to create a new Environment. 

* **Environment Name:** Production
* **Environment Owner:** lead developer or architecture specialist on the project  

* **Pre-deployment conditions:** 
  * If Test had a post-deployment approver, set to: After Environment - Test 
  * Otherwise set this to: Manual only 
  * Add Security: Allow either Alain Joseph or Eric Hutchinson to approve
* **Post-deployment conditions:** none 
* **Tasks:** 
  * *Should exist already after cloning from Dev*
  * Adjust task config, for example resource names. 
  * Add condition for master branch on Agent Phase:
    
     `and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/master'))`
* **Variables:** Depends on the project. Make any necessary adjustments from cloned values.
	