## Overview

In the steps below, a project repository and an associated build pipeline is created in GitHub and Azure DevOps, respectively, along with a template build definition file (YAML).

**Note:** *Even if you are able to create repositories directly in GitHub, follow [the steps below](#Steps) if your repository will contain code. [See Why...](#why-not-just-create-my-code-repository-through-github)*

## Steps

1. In Azure DevOps, queue the build [Create GitHub Repo](https://dev.azure.com/dow-vsts/Market%20Sell/_build?definitionId=541). 
   *  Set `RepoName` in the queue build dialog.
1. Create a build pipeline in Azure DevOps following the steps in [Create Build Pipeline](create-build-pipeline).
1. Create a feature branch.
1. Create a pull request (PR).
1. Add your initial application project and push the changes. Pushing changes to the feature branch should automatically trigger a PR build at this point.
1. Edit build definition file `.vsts-ci.yml` to add any necessary build steps specific to your application project. It is strongly suggested that you first create a build pipeline directly in Azure DevOps using one of the built-in templates to experiment with the build steps and quickly customize them using the GUI. Once you're sure that you have the desired build pipeline, copy-paste the YAML content from Azure DevOps to the `.vsts-ci.yml` file. Push your changes.
    
    **Note:**  *Make sure you don't remove the publishing step of the `/deploy` directory and the mandatory static code analysis phase from the `.vsts-ci.yml` file.*
1. Once done, request peer review in the PR and merge to master to persist changes.

---

## FAQ

### Why not just create my code repository through GitHub?

The automated repository creation [does a lot for you](https://github.com/Dow/devops/tree/master/script-library/azure-devops-scripts/create-github-repo/README.md), so you don't have to. Automating this saves time while ensuring:

* We're being consistent between projects.
* We're following Dow's standards right from the start, including:
  * required static security scans for any web app that's deployed to the Internet, and
  * required pull request reviews for DevOps enabled projects.
* You can prevent common issues that can happen when doing this manually:
  * Branch policies blocking your new YAML build or Checkmarx scans.
  * Getting the YAML build file syntax correct.
  * GitHub endpoint authorization errors, which can be an issue if you didn't get the YAML syntax correct on your first try.

### What if my repository was already created in GitHub?

Applying some of the steps above can be troublesome, because they need to be done in a specific order. You can run the build [Initialize Existing GitHub Repo](https://dev.azure.com/dow-vsts/Market%20Sell/_build?definitionId=657), but it will overwrite your `README.md` file. Once it's complete you can retrieve your README from your git history.