## Overview

The following steps describe how to customize your build pipeline using the YAML build definition file.

## Steps

1. Create a feature branch and an associated pull request (if you don't have them already).
1. Add your initial application code and push the changes (if you haven't done so yet). Pushing changes to the feature branch should automatically trigger a PR build at this point.
1. Edit build definition file `azure-pipelines.yml` to add any necessary build steps specific to your application project. It is strongly suggested that you first create a build pipeline directly in Azure DevOps using one of the built-in templates and customize it according to your needs leveraging the GUI. Once you're sure that you have the desired build steps, copy-paste the relevant YAML content from Azure DevOps to the `azure-pipelines.yml` file. Push your changes.
    
    **Note:**  *Make sure you don't remove the publishing step for the `/Deploy` directory and the mandatory static code analysis phase from the `azure-pipelines.yml` file.*
1. Once done, request a peer review and merge to master to persist changes.