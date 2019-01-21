:warning: **In preview:** Please contact the Platform team for feedback and/or any inconsistencies

----

## Overview

In Azure, every cloud resource needs to be placed in a resource group. A resource group is a logical container of different cloud resources that belong together.

A project typically has multiple environments and therefore multiple resource groups. You should request a dedicated resource group for each environment.

## Steps

In order to create a resource group, contact your Security Solutions Specialist and provide the following information:
1. Desired name of the resource group according to Dow naming conventions: `RG-<app-name>-<environment-type>-<resource-group-number>`. Typical environment types are:
    - `DV` - Dev
    - `NP` - Test or Non-Prod
    - `PD` - Prod

    *Example:* `RG-CommercialPortal-DV-01`
1. Default Azure region for the Resource Group
1. Developer Active Directory group that should have developer-level access to the resource group.

The Security Solutions Specialist will make sure the developer team will be given the right level of access to the requested resource group depending on the type of associated environment. You can find more information on the [DevOps security concept](https://github.com/Dow/development/blob/master/docs/devops/overview.md#security) in the DevOps Overview documentation.