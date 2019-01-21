:warning: **In preview:** Please contact the Platform team for feedback and/or any inconsistencies

----

## Overview

In the steps below, a project repository and an associated build pipeline is created in GitHub and Azure DevOps, respectively. The following items are automatically added to the repository: 
- Template build definition file (YAML)
- Initial readme file
- `Deploy` folder including initial DevOps automation scripts for Infrastructure as Code (IaC).

**Note:** *Even if you are able to create repositories directly in GitHub, follow [the steps below](#Steps) if your repository will contain code. [See Why...](#why-not-just-create-my-code-repository-through-github)*

## Steps

1. In Azure DevOps, queue the build [Create GitHub Repo](https://dev.azure.com/dow-vsts/Market%20Sell/_build?definitionId=541). Set `RepoName` in the queue build dialog using the following naming convention: `<desired-repo-name>` (use dash instead of spaces). Do not add any variations of a `Dow` prefix to your repo name. Click 'Queue'. This will create a new repository for you within the Dow organization.

    **Note:** _The above described naming convention must be followed as otherwise GitHub will not be able to receive status checks from the associated Azure DevOps build pipeline._
1. Create a new build pipeline in Azure DevOps following the steps in [Create Build Pipeline](create-build-pipeline).

## Q&A

### What if my repository was already created in GitHub?

Applying some of the steps above can be troublesome, because they need to be done in a specific order. You can run the build [Initialize Existing GitHub Repo](https://dev.azure.com/dow-vsts/Market%20Sell/_build?definitionId=657), but it will overwrite your `README.md` file. Once it's complete you can retrieve your README from your git history.

### Why not just create my code repository through GitHub?

The automated repository creation [does a lot for you](https://github.com/Dow/devops/blob/master/script-library/azure-devops-scripts/create-github-repo/README.md), so you don't have to. Automating this saves time while ensuring:

* We're being consistent between projects.
* We're following Dow's standards right from the start, including:
  * required static security scans for any web app that's deployed to the Internet, and
  * required pull request reviews for DevOps enabled projects.
* You can prevent common issues that can happen when doing this manually:
  * Branch policies blocking your new YAML build or Checkmarx scans.
  * Getting the YAML build file syntax correct.
  * GitHub endpoint authorization errors, which can be an issue if you didn't get the YAML syntax correct on your first try.