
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

It will also be important to be able to describe your application briefly in a few short paragraphs, both in technical and non-technical terms, as you fill out various forms or discuss the application with others. If you have the description written ahead of time, that can help quite a bit. Be prepared to answer "who/what/where/when/why".

---

## Steps

### 1. Beginning of Every Project

:information_source: This applies to any new project, whether it's a new app or an update to an existing app.

:information_source: At the end of the project, the files and emails related to any Dow deliverables are required to be saved to the official Dow Market/Sell project file share, for auditing purposes. You can temporarily save them in SharePoint or Teams while you are working on them.

:clock10: Start this as early as possible at the beginning of your project, ideally early in Sprint 0. Some of these steps will depend on each other, so keep close tabs on them.

1. Create or Update the [Application Portfolio Entry](Application-Portfolio)
1. Begin the Security Risk Management process for your project by requesting the [Security Risk Profile](Security-Risk-Management#Risk-Profile) meeting.
1. Complete the [Export Compliance Risk Assessment form](http://ischain.intranet.dow.com/Forms/EC/ec_risk_assessment.asp).
1. Create the initial draft or update the **3.18 Logical Infrastructure Diagram**. 
   - Complete prior to your Risk Profile meeting.
1. Create the initial draft or update the **3.46 Detailed Environment Design** diagram. 
   - Especially important to do early if you need to integrate with other on-premise or cloud systems that will require working with other Dow teams, especially when firewall requests or other approvals are involved. If that's the case and you need details from others outside your team, identify and engage those people early.
1. Data privacy assessment (if required by the Risk Profile)

### 2. Any New Repository

:clock10: Perform these steps prior to any development related to your new repo. In most cases this will be part of Sprint 0 activities.

1. [Request the Creation of App Registration(s)](Request-Creation-of-App-Registrations) (optional)
1. [Request Azure Resource Groups](Request-Azure-Resource-Groups)
1. [Create Repository with Build Pipeline](Create-Repository-with-Build-Pipeline)
1. [Create Initial Release Pipeline](Create-Initial-Release-Pipeline)

### 3. Implementing a Cloud Resource

:information_source: **Prerequisite:** Your repository should already be created as noted above, with at least a barebones build & release pipeline.

:clock10: Start just prior to when you need to begin working on the new resource and related code. You do not need to implement every resource in Sprint 0 if they are not needed right away. In fact, it can be easier to implement your resources in smaller chunks.

1. [Provision](Provision-Cloud-Resources) your resource

1. Develop, configure, and deploy your resource:

   - Develop your code, starting with something basic.

   - [Configure](Configure-Build-Pipeline) the repository's build pipeline.

   - [Configure](Configure-Cloud-Resources) your resource.

   - [Configure](Configure-App-Registrations)  your App Registration(s). (optional)
     
     :warning: Take into account the timing and coordination required for this due Dow's Admin Consent process for Required Permissions!

   - Open a Pull Request, review, and merge.

   - Use Azure DevOps to provision your infrastructure, configure your resources, and deploy code. This will happen from `master` branch.

   - Request Admin Consent for any new App Registration permissions (as needed, in each environment). _Note that this usually takes at least overnight to complete._

   :repeat: Repeat the steps above...
---

Other tasks that could be moved to resource specific sections?

- [Request Access for Automated Database Deployments](Request-Access-for-Automated-Database-Deployments) (optional)
- [Request Adding User Groups to App Registrations](Request-Adding-User-Groups-to-App-Registrations) - _should be an implementation detail for App Registrations_
