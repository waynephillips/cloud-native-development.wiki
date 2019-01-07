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

For both artifacts, follow the steps described in the [Add Artifact in the Release Definition](https://github.com/Dow/development/wiki/Provision-and-Configure-Cloud-Resources#add-artifact-to-release-definition) section of the resource configuration documentation.

**Note:** _In the case of the Azure AD module, make sure you do NOT enable Continuous Deployment for resource artifacts. This is important as backward compatibility cannot be guaranteed._

#### Enable Continuous Deployment for Build Artifact
For your build artifact, you should enable Continuous Deployment as the following:
1. 

#### Adding Azure AD Module as Artifact


Note: Do NOT enable Continuous Deployment for resource artifacts. This is important as backward compatibility cannot be guaranteed for IaC templates.

### Configure Environments

### Dev
1. Name your initially created stage as Dev. This is going to be your first environment in the pipeline.
If there's an existing Environment, use it for Dev. Otherwise create an new Environment 

* **Environment Name:** Dev
* **Environment Owner:** lead developer or architecture specialist on the project  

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
	