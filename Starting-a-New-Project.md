
## Overview

Whether you are building a new application or starting work on the next version of an existing application, the steps below can help guide your team.

## Prerequisites

**Do you know what platform/infrastructure resources you'll need?** 

You should have a good idea about which Azure resources and development tools you're planning to use in your project, especially the ones needed in the first few sprints. If you are planning to use something that has not been included in our DMC DevOps enabled services or approved architecture, this should be raised as a risk to your project during the architecture and technical design reviews. It could affect delivery timelines since we may not be able to implement them as quickly, and may require additional security reviews.

**Have you performed the Architecture Canvas and Technical Design reviews?** 

To automate the environment provisioning, configuration and deployment through DevOps, these reviews will help make sure you're heading in the right direction. This will also help make sure you're choosing the best tools to complete your project efficiently and to help prevent costly adjustments in later sprints.

**Will you be developing any reusable components?** 

Before you start, you should identify any planned microservices or reusable libraries (such as Nuget/npm) that will be implemented as part of your current project. Microservices and other shared libraries should be in their own repository and have separate deployment pipelines, so they can be independently deployable. This means you will have to perform some of the steps below for each of these components.

Each repository should contain the application code and enough details to define the infrastructure/platform. It should have just one build definition and one release definition. If you think you need multiple builds or releases, it's a good indication that you should be using a separate repository.

**Do you know the official name for your application?**

You'll need to name quite a few things in the steps ahead, so it's good to make sure you know what name to use.

---

## Steps

### 1. At the Start of Every Project

:information_source: This applies to any new project, whether it's a new app or an update to an existing app.

:clock10: Start this as early as possible at the beginning of your project, ideally early in Sprint 0.

1. [Create or Update the Application Portfolio Entry](#)
1. [Initiate Security Risk Assessment process](Initiate-Risk-Assessment)
1. [Initiate the Export Compliance Assessment](#)

### 2. Any New Repository

:clock10: Perform these steps prior to any development related to your new repo. In most cases this will be part of Sprint 0 activities.

1. [Request the Creation of App Registration(s)](Request-Creation-of-App-Registrations) (optional)
1. [Request Azure Resource Groups](Request-Azure-Resource-Groups)
1. [Create Repository with Build Pipeline](Create-Repository-with-Build-Pipeline)
1. [Scaffold IaC Directory and File Structure](Scaffold-IaC-Directory-and-File-Structure)
1. [Create Initial Release Pipeline](vsts-application-release)

### 3. Implementing a Resource

:information_source: **Prerequisite:** Your repository should already be created as noted above, with at least a barebones build & release pipeline.

:clock10: Start just prior to when you need to begin working on the new resource and related code. You do not need to implement every resource in Sprint 0 if they are not needed right away. In fact, it can be easier to implement your resources in smaller chunks.

1. [Provision](Provision-and-Configure-Cloud-Resources) your resource

1. Develop, configure, and deploy your resource:

   - Develop your code, starting with something basic.

   - [Update](Configure-YAML-Build-Definition) the repository's YAML build definition.

   - [Configure](Provision-and-Configure-Cloud-Resources#configure-a-cloud-resource) your resource.

   - [Configure your App Registration(s)](Configure-App-Registrations). 
     
     :warning: Take into account the timing and coordination required for this due Dow's Admin Consent process for Required Permissions!

   - Open a Pull Request, review, and merge.

   - Use Azure DevOps to provision your infrastructure, configure your resources, and deploy code. This will happen from `master` branch.

   - Request Admin Consent for any new App Registration permissions (as needed, in each environment). _Note that this usually takes at least overnight to complete._

   :repeat: Repeat the steps above...
---

Other tasks that could be moved to resource specific sections?

- [Request Access for Automated Database Deployments](Request-Access-for-Automated-Database-Deployments) (optional)
- [Request Adding User Groups to App Registrations](Request-Adding-User-Groups-to-App-Registrations) - _should be an implementation detail for App Registrations_
