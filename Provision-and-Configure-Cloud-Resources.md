_Will be a new page with more steps. Rename as appropriate. This should explain the approach to build out the release pipeline, and can link to individual resource types._
Start implementing your individual resources. You may want to perform these steps as independent pull requests.

## Overview
This page describes the necessary steps to take to provision and configure cloud resources using Infrastructure as Code (IaC). The steps described below should be applied to each cloud resource that needs to be part of the overall cloud architecture for a solution.

You can also find further references to the cloud resources currently supported in the Resource Library in the ??? section.

## Prerequisites
### DevOps and IaC Concept Overview
It is essential that you understand the high-level DevOps and IaC concepts before trying to implement them. Please check out the [DevOps Overview](https://github.com/Dow/development/blob/devops-docs/docs/devops/overview.md#devops) documentation if you haven't done so.

### Recommended Repository and Release Pipeline Structures
This documentation assumes that you use the repository and release pipeline structures described in [Create Repository with Build Pipeline](Create-Repository-with-Build-Pipeline) and [Create Initial Release Pipeline](vsts-application-release) steps.

## Preparation Steps
Need to be done for the first time / resource

### Create Repository Structure
- If first time, create configuration orchestration script and update build definition (YAML)

### Modify Build Definition

### Create Release Structure
- if first time, create phases (provision, etc.) (recommended)

## Provision a Cloud Resource
- Wire up necessary resources in release
define input variables if possible in repo
- save release definition, create and run release

## Configure a Cloud Resource
- Add directory for resource, create config script
- Refer to resource-specific doc for configuration examples


---

## Q&A

### asd

### asd