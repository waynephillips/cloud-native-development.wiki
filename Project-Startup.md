
## Intro
This documentation described the necessary steps to take when starting with a new software development project.

In DevOps, the repository of an application project is the entry point for any automated change - whether it's infrastructure or application related. Changes originating from the same repository typically trigger the same automation workflow. Therefore, it is important to choose the right segregation of services/repositories. 

In general, services related to the same application development project should be organized in a single dedicated repository. Nevertheless, you might decide to create additional repositories for reusable/shared components such as a microservice or a Nuget package. This is a good practice whenever the service or code base will be likely reused in other applications and should be therefore independently deployable. To achieve this segregation, you should follow the steps described below for each of your dedicated services.

## Steps

**For each project or shared service/component**, follow these steps: 

1. Initiate Risk Assessment
1. [Create Repository with Build Pipeline](Create-Repository-with-Build-Pipeline)
1. [Request creation of App Registration(s)](https://github.com/Dow/devops/blob/master/resources/azure-ad-application/README.md#creating-an-app-registration) (optional)
1. Provision Cloud Resources Using IaC
1. Request Access to Resources
1. Configure Cloud Resources Using IaC
1. Update App Registration(s) (optional)
1. Request Adding User Groups to App Registrations

1. Scaffold out deploy folder based on resources required _(Coming Soon)_

1. [Create initial (skeleton) Release definition](vsts-application-release)

    **Note:** At this point you should have a Build and Release Pipeline in place, but it won't really accomplish very much (if anything) yet.
---
5. For each of your resources: [Add a resource to your pipeline](Add-resource-to-pipeline) to provision, configure, and deploy it.
1.
1.