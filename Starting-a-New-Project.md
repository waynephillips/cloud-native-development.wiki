:warning: **In preview:** Please contact the Platform team for feedback and/or any inconsistencies

----

## Overview

Whether you are building a new application or starting work on the next version of an existing application, the steps below can help guide your team.

## Prerequisites
* You should have a good understanding of the [DevOps and project delivery processes](https://github.com/waynephillips/cloud-native-development/blob/master/docs/devops/overview.md) in place for the global Digital Marketplace Center
* [Do you have an official name for your application?](#do-you-have-an-official-name-for-your-application)
* [Do you have a good description for your application?](#do-you-have-a-good-description-for-your-application)
* [Have you performed the Architecture Canvas and Technical Design reviews?](#have-you-performed-the-architecture-canvas-and-technical-design-reviews)
* [Do you know what platform/infrastructure resources you'll need?](#do-you-know-what-platforminfrastructure-resources-youll-need)
* [Will you be developing any reusable components?](#will-you-be-developing-any-reusable-components)


## Steps

### 1. Start the required Dow project deliverables & tasks

Every project will need to address the items below. Many of these also apply to POC's and pilots.

**Begin in Sprint 0** since some of these processes will last several sprints. It will be important to start them as early as possible to avoid project delays.

- Create or update the [Application Portfolio](Application-Portfolio) entry
- Begin the [Security Risk Management](Security-Risk-Management) process by [requesting the Risk Profile meeting](Security-Risk-Management#Risk-Profile)
- Submit the [Export Compliance Risk Assessment](http://ischain.intranet.dow.com/Forms/EC/ec_risk_assessment.asp) form
- A **3.46 Detailed Environment Design** diagram may be required if you need to work with other Dow teams (especially network/firewall) to integrate with other on-premise or cloud systems.

These are required if triggered by the Risk Profile:

- Data Privacy Assessment
- Security Risk Assessment & Validation

:information_source: At the end of the project, for auditing purposes, you will need to save the files and emails related to any Dow deliverables to the official Dow Market Sell project file share. In the meantime, your team should agree on the location to store the files while you are gathering or authoring them. It may make sense to store some documentation in your GitHub repository, while others such as sensitive security documents or approval emails should not be stored in GitHub.

### 2. Create any new GitHub repositories

If your project will require any new GitHub repositories, the steps below are the best way to create your GitHub repo and initial build and release pipelines in Azure DevOps.

**Begin in Sprint 0** or as soon as you know that you need a new repository. However make sure that you've reviewed the [prerequisites](#Prerequisites) first to avoid "expensive" rework.

1. [Request Azure Resource Groups](Request-Azure-Resource-Groups)
1. [Create Repository with Build Pipeline](Create-Repository-with-Build-Pipeline)
1. [Create Initial Release Pipeline](Create-Initial-Release-Pipeline)

### 3. Implement your cloud services

If your repository has been created as noted above, with a build and release pipeline, you can begin provisioning and configuring any [DevOps-enabled resources](https://github.com/Dow/devops#resource-library) and deploy your code.

**Start the following steps as needed** to implement new cloud services:
- [Manage App Registrations](App-Registrations)
- [**Provision** a cloud resource](Provision-and-Configure-Cloud-Resources)
  - Configure a [Custom Domain](Custom-Domain-Name) for Production
- [**Configure** a cloud resource](Provision-and-Configure-Cloud-Resources#Configure-a-Cloud-Resource)
- [Configure the project's **build** steps](Configure-Build-Pipeline)

**Note**: _You do not necessarily need to implement resources that are not needed right away in Sprint 0. In fact, it can be easier to implement your resources in smaller chunks._

---

## Q&A

### Do you have an official name for your application?

You'll need to provide the application name for several steps as you start a project, so it's recommended to provide a name that won't be changing. 

### Do you have a good description for your application?

You will need to describe your application briefly in a few short paragraphs, both in technical and non-technical terms, as you fill out various forms or discuss the application with other teams. If you have the description written ahead of time, that can help quite a bit. Be prepared to answer "who/what/where/when/why".

### Have you performed the Architecture Canvas and Technical Design reviews? 

To automate the environment provisioning, configuration, and deployment through DevOps, these reviews will help make sure you're heading in the right direction. This will also help make sure you're choosing the best tools to complete your project efficiently, preventing time-consuming adjustments in later sprints.

### Do you know what platform/infrastructure resources you'll need? 

You should have a good idea about which Azure resources and development tools you're planning to use in your project, especially the ones needed in the first few sprints. If you are planning to use something that has not been included in our [DevOps enabled services](https://github.com/Dow/devops/blob/master/README.md#resource-library) or approved architecture, this should be raised as a risk to your project during the architecture and technical design reviews. It could affect delivery timelines since you may not be able to implement them as quickly, and may require additional security reviews.

### Will you be developing any reusable components? 

Before you start, you should identify any planned microservices or reusable libraries (such as Nuget/npm) that will be implemented as part of your current project. Microservices and other shared libraries should be in their own repository and have separate release pipelines, so they can be independently deployable.

Each repository should contain the application code and enough details to define the infrastructure/platform. It should have just one build pipeline and one release pipeline. If you think you need multiple builds or releases, it's a good indication that you should be using a separate repository.

### What if your team needs to use a cloud service that is not supported in the Resource Library?
If you have a strong technical reason for using a cloud service not provided by the Resource Library out of the box, you have the option to provision and configure the required service by developing Infrastructure as Code (IaC) directly in your project repository. Obviously, this usually takes some considerable efforts and the additional time required should be taken into account in the project planning phase. Please reach out to the Platform team and/or your AS if you think an unsupported service should be implemented in your project. The DMC Tech Architecture Team will evaluate the architectural change as well as the potential need for making the cloud service shareable.

### What if your project needs a cloud service or configuration that cannot be fully automated?
Please work with the Platform team together in this scenario. For edge cases, the Platform team has access to manually provision and configure cloud services in any of the deployment stages.