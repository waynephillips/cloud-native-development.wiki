
## Note

A project might consist of multiple components (frontend/backend/microservices). In that case you should follow these steps for each of the components, meaning that each one will have its own repository and deployment pipeline, allowing you to deploy the components independently.

If you need to share a Visual Studio project between components, perhaps it can be converted to a Nuget package or be separated out to its own microservice. *Let's discuss in the Technical Architecture meeting as the need arises.*

## Steps

1. [Create & initialize your GitHub repository](Creating-Github-Repositories)
1. [Create your intial YAML Build definition](create-build-definition)
1. [Publish the deployment artifact](#) *(Coming Soon)*
1. [Customize your YAML build steps for your app](YAML-build-getting-started)
1. [Create your Release definition](vsts-application-release) to provision, configure, and deploy your app
