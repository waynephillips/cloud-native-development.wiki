
## Intro

In general, services related to the same application development project should be organized in a single dedicated repository. Nevertheless, you might decide to create additional repositories for reusable/shared components such as a microservice or a Nuget package. This is a good practice whenever the service or code base will be likely reused in other applications. These shared services should be each independently deployable. To accomplish this, follow the steps below and create separate repositories with build and deployment pipelines.

## Steps

**For each project or shared service/component**, follow these steps: 

1. [Create Repository with Build Pipeline and Build Definition File](Create-Repository-with-Build-Pipeline)

1. [Create your intial YAML Build definition](create-build-definition)

1. [Request creation of App Registration(s)](https://github.com/Dow/devops/blob/master/resources/azure-ad-application/README.md#creating-an-app-registration) (optional)

1. Scaffold out deploy folder based on resources required _(Coming Soon)_

1. [Create initial (skeleton) Release definition](vsts-application-release)

    Note: At this point you should have a Build and Release Pipeline in place, but it won't really accomplish very much (if anything) yet.

1. For each of your resources: [Add a resource to your pipeline](Add-resource-to-pipeline) to provision, configure, and deploy it.
