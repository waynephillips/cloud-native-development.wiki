_This should also include the following steps:_
- _Add application code to repository (create app project/solution) and customize YAML (recommending using GUI first and then copy YAML code) -> Should be one of the very last steps_
- _Automated scaffolding of initial repo IaC folder/file structure with an explanation of the structure. For example: _
_### Release Variables_
_The scaffolded repository includes a `deploy\ReleaseVariables\Json` directory in which all release variables are stored for deployments. Within the folder, there are JSON files associated with each stage as well as a stage-agnostic release variable file. Any release variable should be added in one of these files instead of directly storing them in Azure DevOps for the sake of version control and due to some Azure-DevOps limitations._

- _We should also consider including the IaC publishing step (deploy folder) in the YAML template_

- _A section to give information about file and folder structure_

## Overview

In the following steps described below, a project repository and an associated build pipeline is created in GitHub and Azure DevOps, respectively, along with a template build definition file (YAML).

**Note:** Even if you are able to create repositories directly in GitHub, follow [the steps below](#Steps) if your repository will contain code. [See Why...](#why-not-just-create-my-code-repository-through-github).

## Steps

1. In Azure DevOps, queue the build [Create GitHub Repo](https://dev.azure.com/dow-vsts/Market%20Sell/_build?definitionId=541). 
   *  Set `RepoName` in the queue build dialog.
2. Create a build pipeline in Azure DevOps following the steps in [Create Build Pipeline](create-build-pipeline).
3. Create a feature branch and edit the build definition file `.vsts-ci.yml` to add any necessary build steps specific to your project. Create pull request (PR) and merge to master to persist changes. Pushing changes to the feature branch should trigger an automated build every time after creating a PR. 

---

## Q&A

### Why not just create my code repository through GitHub?

The following steps are performed during an automated repository creation:
* Add `README.md` and `CONTRIBUTING.md` templates to help with standardization across our projects.
* Set the branch policies on `master` to require:
  * Code reviews through Pull Requests
  * Ensure the code builds and runs all required tests successfully (Checkmarx, unit testing, etc)
* Create the default YAML build file with Checkmarx static code scans, which are required by Dow policy when deploying to Internet facing locations. The YAML file can be difficult to setup after branch policies are applied. (due to YAML syntax issues, GitHub endpoint authorization, etc.)

### What if my repository was already created in GitHub?

Applying some of the steps above can be troublesome, because they need to be done in a specific order. You can run the build [Initialize Existing GitHub Repo](https://dev.azure.com/dow-vsts/Market%20Sell/_build?definitionId=657), but it will overwrite your `README.md` file. Once it's complete you can retrieve your README from your git history.