## Overview

This page provides a guide as to how to create and configure an initial release pipeline.

## Prerequisites
Before start, you should have:
- a GitHub project repository
- build definition
- at least one build with a publish build artifact (meaning that your build ran successfully at least once).

## Steps

### Create Release Definition
1. In Azure DevOps, create a new release definition
1. Choose empty job
1. Save release definition using a descriptive name that includes your project name at a minimum. Use dashes instead of spaces per convention.


**Template:** Empty process  

## Configure Release 

Set the release definition name to the same name as the repo (default). 

## Add Artifact 

| Source type               | Build                       |
|:--------------------------|:----------------------------|
| Project                   | Market Sell                 |
| Source / Build Definition | Select the build definition |

* Enable Continuous Deployment 
* Add branch filter for "Build Definition's default branch"

## Configure Environments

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
	