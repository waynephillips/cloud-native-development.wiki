## Intro

For the simplest and least troublesome approach, you should try implementing your resource provisioning, configuration, and deployment one at a time, ideally each on their own Pull Request.

## Steps

1. Define its environment variables
1. Configure its provisioning task(s)
1. If there's inital code to deploy to it: [Customize your YAML build steps for your app](YAML-build-getting-started)
1. Edit the resource configuration scripts

**Example**

Each of these could be implemented separately.

- Create App Reg
- App Service Plan & Web App
- API App
- Function App
- Key Vault
- SQL Database