
## Overview

Whether you are building a new application or starting work on the next version of an existing application, the steps below can help guide your team.

### Prerequisites

**Have you performed the Architecture Canvas and Technical Design reviews?** 

To automate the environment provisioning, configuration and deployment through DevOps, these reviews will help make sure you're heading in the right direction. This will help make sure you're choosing the best tools for your project, to help prevent costly adjustments in later sprints.

**Do you know what platform/infrastructure resources you'll need?** 

You should have a good idea, at least a solid starting point, for what Azure resources and development tools you're planning to implement. It may be especially helpful to know which ones you'll need to implement in the beginning sprint(s), so you could delay implementation on components that may end up changing later. You'll want to make sure that these tools are suppored in Azure and ideally are compatible with our DevOps automation tooling. Otherwise this could affect your ability to quickly implement your project.

**Will you be developing any reusable components?** 

Before you start, you should identify any planned microservices or reusable libraries (such as Nuget/npm) that will be implemented as part of your current project. Microservices and other shared libraries should be in their own repository and have separate deployment pipelines, so they can be independently deployable. This means you will have to perform some of the steps below for each of these components.

Each repository should contain the application code and enough details to define the infrastructure/platform. It should have just one build definition and one release definition. If you think you need multiple builds or releases, it's a good indication that you should be using a separate repository.

**Do you know the official name for your application?**

You'll need to name quite a few things in the steps ahead, so it's good to make sure you know what name to use.

---

## Steps

### 1. Every Project...

> _**For:** Every new project whether it's a new app or an update to an existing app._
>
> _**Timeline:** As early as possible at the start of your project, ideally at the very beginning of Sprint 0._


1. [Create or Update the Application Portfolio entry](#)
1. [Initiate Security Risk Assessment process](Initiate-Risk-Assessment)
1. [Initiate the Export Compliance Assessment](#)

### 2. Any new Repository & Pipeline for your project...

> _**Timeline:** Perform these steps prior to any development related to your new repo. In most cases this will be part of Sprint 0 activities._

1. [Request Creation of App Registration(s)](Request-Creation-of-App-Registrations) (optional)
1. [Request Azure Resource Groups](Request-Azure-Resource-Groups)
1. [Create Repository with Build Pipeline](Create-Repository-with-Build-Pipeline)
1. [Create Initial Release Pipeline](vsts-application-release)

### 3. Any new Resource in your Pipeline...

> _**Timeline:** Just prior to when you need to start working on the new resource and related code. You do not need to implement every resource in Sprint 0 if they are not needed right away._
>
> _**Prerequisite:** Your repository should already be created as noted above, with at least a barebones build & release pipeline._


For each resource that your repository defines, you'll need to setup the **infrastructure provisioning** and optionally **configuration** and **code deployment** for that resource, by following these steps:

1. [Update App Registration(s)](Update-App-Registrations) (optional)
1. [Provision Cloud Resources](Provision-and-Configure-Cloud-Resources)
1. [Configure Cloud Resources](Provision-and-Configure-Cloud-Resources)
1. Create simple code project, and add build steps to YAML build
1. Deploy your code

---

Other tasks that could be moved to resource specific sections?

- [Request Access for Automated Database Deployments](Request-Access-for-Automated-Database-Deployments) (optional)
- [Request Adding User Groups to App Registrations](Request-Adding-User-Groups-to-App-Registrations) - _should be an implementation detail for App Registrations_
