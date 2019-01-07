## Overview

This page provides a guide as to how to create and configure an initial release pipeline.

## Prerequisites
Before start, you should have:
- a GitHub project repository
- an initial set of scaffolded IaC scripts
- a build definition
- at least one build with a published artifact (meaning that your build ran successfully at least once).

In addition to the above points, you should have a good understanding of the [different IaC script components and associated release pipeline structure](IaC-Script-and-Release-Pipeline-Structure).

## Steps

### Create Release Definition
1. In Azure DevOps, create a new release definition
1. Choose empty job
1. Save release definition. Set the release definition name to the same name as the repository (default). Use dashes instead of spaces per convention.

### Add Initial Artifacts
Initially, the following artifacts need to be added to enable for DevOps automation:
- Azure AD module artifact (if the project includes any app registrations)
- Your build artifact published from your GitHub repository.

#### Adding Azure AD Module as Artifact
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

### Configure Environments

#### Dev

##### Configure Stage
1. Click on the stage stamp
1. Name your initially created stage as Dev. This is going to be your first environment in the pipeline

##### Configure Pre-deployment Conditions
1. Set the stage owner based on the information provided below.
1. Click on the Pre-deployment conditions.

##### Configure Post-deployment Conditions
1. 
1. 

* **Stage Name:** Dev
* **Stage Owner:** Developer team  

* **Pre-deployment conditions:** Trigger: After Release 
* **Post-deployment conditions:** none 
* **Tasks:** Depends on the project
* **Variables:** Depends on the project

### Test

Go back to the Pipeline. Clone Dev to create a new Environment. 

* **Environment Name:** Test
* **Environment Owner:** lead developer or architecture specialist on the project  

* **Pre-deployment conditions:** Trigger: Manual Only
* **Post-deployment conditions:** 
  * (optional) Enable post-deployment approvals, and set to: the current dev team, Architect Specialist, or Product Owner
* **Tasks:** 
  * *Should exist already after cloning from Dev*
  * Adjust task config, for example resource names. 
  * Add condition for master branch on Agent Phase:
    
     `and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/master'))`
* **Variables:** Depends on the project. Make any necessary adjustments from cloned values. 
 
### Production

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
 
## Options

**Release name format:** TBD
	