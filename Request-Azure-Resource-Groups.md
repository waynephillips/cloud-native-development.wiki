In Azure, every cloud resource needs to be placed in a resource group. A resource group is a logical container of different cloud resources that belong together.

In a project, multiple resource groups are typically created for different environments (Dev, Test, Prod, etc.).

In order to create a resource group, contact your Security Solutions Specialist and provide the following information:
1. Desired name of the resource group according to Dow naming conventions: `RG-<app-name>-<environment-type>-<resource-group-number>`. 

    *Example:* `RG-CommercialPortal-DV-01`, where:
    - `RG` stands for Resource Group
    - `CommercialPortal` is the name of the app
    - `DV` stands for Dev environment. For Test, use `NP`; for Prod, use `PD`
    - `01` is a number used for differentiating between multiple resource groups in the same environment
2. Type of the environment the resource group will be used for (Dev,Test, Prod, etc.)
3. Developer team

The Security Solutions Specialist will make sure the developer team will be given the right level of access to the requested resource group based on the DevOps security concept described in ???