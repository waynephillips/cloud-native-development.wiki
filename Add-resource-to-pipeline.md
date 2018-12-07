### For each resource

For the simplest approach, do the following one at a time for each of your resources, ideally each on their own Pull Request:

1. Define its environment variables
1. Configure its provisioning task(s)
1. If there's inital code to deploy to it: [Customize your YAML build steps for your app](YAML-build-getting-started)
1. Edit the resource configuration scripts

This approach will help simplify your implementation, and help reduce the amount of troubleshooting you will need to do if something goes wrong.

**Example**

Each of these could be implemented separately in the following order.

- Create App Reg
- App Service Plan & Web App
- API App
- Function App
- Key Vault
- SQL Database