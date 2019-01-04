[WiP]

## Overview

asdf

### IaC Directory and File Structure
The scaffolded file and folder structure consist of the following components:
```
repo
|   ...
└───deploy
    └───AppRegistrations
    |       AppRegistrations.dev.json
    |       AppRegistrations.test.json
    |       AppRegistrations.prod.json
    └───Dependencies
    └───PreDeploy
    |   └───<cloud-service-01>
    |   |       Configure<cloud-service-01>.ps1
    |   └───<cloud-service-02>
    |           Configure<cloud-service-02>.ps1
    |   ...
    |       PreDeploy.ps1
    |       Predeploy_SetApplicationKey.ps1
    └───ReleaseVariables
        └───Json
                ReleaseVariables.all.json
                ReleaseVariables.dev.json
                ReleaseVariables.prod.json
                ReleaseVariables.test.json
        SetReleaseVariables.ps1
```
The following sections provide more details on the different components.
#### App Registrations

#### Dependencies

#### PreDeploy Folder

#### Release Variables
## Steps

1. asdf