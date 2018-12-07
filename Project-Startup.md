
## Note

A project might consist of multiple components (frontend, backend, microservices). In that case you should follow these steps for each of the components, meaning that each one will have its own repository and deployment pipeline, allowing you to deploy the components independently.

If you need to share a Visual Studio project between components, perhaps it can be converted to a Nuget package or be separated out to its own microservice. *Let's discuss in the Technical Architecture meeting as the need arises.*

## Steps

1. [Create & initialize your GitHub repository](Creating-Github-Repositories)
1. [Create your intial YAML Build definition](create-build-definition)
1. Scaffold out deploy folder based on resources required _(Coming Soon)_
1. [Create initial (skeleton) Release definition](vsts-application-release)

   At this point you should have a Build and Release Pipeline in place, but it won't really accomplish very much (if anything) yet.

1. For each of your resources: [Add resource to your pipeline](Add-resource-to-pipeline) to provision, configure, and deploy it.
