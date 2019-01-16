
## Overview

Whether you are building a new application or starting work on the next version of an existing application, the steps below can help guide your team.

## Prerequisites

* [Do you know what platform/infrastructure resources you'll need?](#do-you-know-what-platforminfrastructure-resources-youll-need)
* [Have you performed the Architecture Canvas and Technical Design reviews?](#have-you-performed-the-architecture-canvas-and-technical-design-reviews)
* [Will you be developing any reusable components?](#will-you-be-developing-any-reusable-components)
* [Do you know the official name for your application?](#do-you-know-the-official-name-for-your-application)


## Steps

### 1. Start the required Dow project deliverables & tasks

Every project will need to address the items below. Many of these also apply to POC's and pilots.

**Begin in Sprint 0** since some of these processes will last several sprints. It will be important to start them as early as possible to avoid project delays.

- Create or update the [Application Portfolio](Application-Portfolio) entry
- Begin the [Security Risk Management](Security-Risk-Management) process by [requesting the Risk Profile meeting](Security-Risk-Management#Risk-Profile)
- Submit the [Export Compliance Risk Assessment](http://ischain.intranet.dow.com/Forms/EC/ec_risk_assessment.asp) form
- Infrastructure & Environment diagrams
  - Complete a draft of your **3.18 Logical Infrastructure Diagram** prior to your Risk Profile meeting in case it helps for clarification.
  - Be prepared with your **3.46 Detailed Environment Design** diagram if you need to work with other Dow teams (especially network/firewall) to integrate with other on-premise or cloud systems.

These are required if triggered by the Risk Profile:

- Data Privacy Assessment
- Security Risk Assessment & Validation

:information_source: At the end of the project, for auditing purposes, you will need to save the files and emails related to any Dow deliverables to the official Dow Market Sell project file share. In the meantime, your team should agree on the location to store the files while you are gathering or authoring them. It may make sense to store some documentation in your GitHub repository, while others such as sensitive security documents or approval emails should not be stored in GitHub.

### 2. Create any new GitHub repositories

If your project will require any new GitHub repositories, the steps below are the best way to create your GitHub repo and initial build and release pipelines in Azure DevOps.

**Begin in Sprint 0** or as soon as you know that you need a new repository. However make sure that you've reviewed the [prerequisites](#Prerequisites) first to avoid "expensive" rework.

1. [Request the Creation of App Registration(s)](Request-Creation-of-App-Registrations) (optional)
1. [Request Azure Resource Groups](Request-Azure-Resource-Groups)
1. [Create Repository with Build Pipeline](Create-Repository-with-Build-Pipeline)
1. [Create Initial Release Pipeline](Create-Initial-Release-Pipeline)

### 3. Implement your cloud resources

If your repository has been created as noted above, with a build and release pipeline, you can begin provisioning and configuring any [DevOps-enabled resources](https://github.com/Dow/devops#resource-library) and deploy your code.

**Start these steps as needed**, just prior to when you need to begin working on the new cloud resource and the related code. You do not need to implement resources in Sprint 0 that are not needed right away. In fact, it can be easier to implement your resources in smaller chunks.

1. [Provision your resource](Provision-Cloud-Resources)
1. Develop, configure, and deploy your resource:
1. Develop your code, starting with something basic
1. [Configure the repository's build pipeline](Configure-Build-Pipeline)
1. [Configure your resource](Configure-Cloud-Resources)
1. [Configure your App Registration(s)](Configure-App-Registrations). (optional)<br>
   :warning: Take into account the timing and coordination required for this due Dow's Admin Consent process for Required Permissions!
1. Open a Pull Request, review, and merge. Once merged to `master`, Azure DevOps can provision your infrastructure, configure your resources, and deploy code.
1. Request Admin Consent for any new App Registration permissions (as needed, in each environment). <br>
   _Note that this usually takes at least overnight to complete._
   
:repeat: Repeat the steps above as needed...

---

Other tasks that could be moved to resource specific sections?

- [Request Access for Automated Database Deployments](Request-Access-for-Automated-Database-Deployments) (optional)
- [Request Adding User Groups to App Registrations](Request-Adding-User-Groups-to-App-Registrations) - _should be an implementation detail for App Registrations_

---

## Q&A

### Do you know what platform/infrastructure resources you'll need? 

You should have a good idea about which Azure resources and development tools you're planning to use in your project, especially the ones needed in the first few sprints. If you are planning to use something that has not been included in our [DevOps enabled services](https://github.com/Dow/devops/blob/master/README.md#resource-library) or approved architecture, this should be raised as a risk to your project during the architecture and technical design reviews. It could affect delivery timelines since we may not be able to implement them as quickly, and may require additional security reviews.

### Have you performed the Architecture Canvas and Technical Design reviews? 

To automate the environment provisioning, configuration and deployment through DevOps, these reviews will help make sure you're heading in the right direction. This will also help make sure you're choosing the best tools to complete your project efficiently and to help prevent costly adjustments in later sprints.

### Will you be developing any reusable components? 

Before you start, you should identify any planned microservices or reusable libraries (such as Nuget/npm) that will be implemented as part of your current project. Microservices and other shared libraries should be in their own repository and have separate deployment pipelines, so they can be independently deployable. This means you will have to perform some of the steps below for each of these components.

Each repository should contain the application code and enough details to define the infrastructure/platform. It should have just one build definition and one release definition. If you think you need multiple builds or releases, it's a good indication that you should be using a separate repository.

### Do you know the official name for your application?

You'll need to name quite a few things in the steps ahead, so it's good to make sure you know what name to use. 

It will also be important to be able to describe your application briefly in a few short paragraphs, both in technical and non-technical terms, as you fill out various forms or discuss the application with others. If you have the description written ahead of time, that can help quite a bit. Be prepared to answer "who/what/where/when/why".