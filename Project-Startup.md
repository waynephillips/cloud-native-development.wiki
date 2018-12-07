
## Intro

For your project, you might decide to create a reusable microservice or a sharable Nuget package along with your "core" application. Each of these should be independently deployable. To accomplish this, you should have separate repositories and deployment pipelines for each independently-deployable service or package.

## Steps

**For each independently deployable service/component**, follow these steps: 

1. [Create & initialize your GitHub repository](Creating-Github-Repositories)

1. [Create your intial YAML Build definition](create-build-definition)

1. Request creation of App Registration(s) _(optional)_

1. Scaffold out deploy folder based on resources required _(Coming Soon)_

1. [Create initial (skeleton) Release definition](vsts-application-release)

    Note: At this point you should have a Build and Release Pipeline in place, but it won't really accomplish very much (if anything) yet.

1. For each of your resources: [Add a resource to your pipeline](Add-resource-to-pipeline) to provision, configure, and deploy it.
