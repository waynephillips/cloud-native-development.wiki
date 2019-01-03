- Security Solutions Specialist -> makes sure right level of access depending on environment type
- For more information on access levels in different environments -> high level devops documentation
In Azure, every cloud resource needs to be placed in a resource group. A resource group is a logical container of different cloud resources that belong together.

In a project, multiple resource groups are typically created for different environments (Dev, Test, Prod, etc.).

In order to create a resource group, contact your Security Solutions Specialist and provide the following information:
1. Desired name of the resource group according to Dow naming conventions. Example: `RG-CommercialPortal-DV-01`, where:
    - RG stands for Resource Group
    - CommercialPortal is the name of the app
    - DV stands for Dev environment
    - 01 is a number used for differentiating between multiple resource groups in the same environment
2. Type of the environment the resource group will be used for (Dev,Test, Prod, etc.)