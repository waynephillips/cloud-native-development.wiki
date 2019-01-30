:warning: **In preview:** Please contact the Platform team for feedback and/or any inconsistencies

----

## Overview

In the steps below, a project repository and an associated build pipeline is created in GitHub and Azure DevOps, respectively. The following items are automatically added to the repository: 
- Template build definition file (YAML)
- Initial readme file
- `Deploy` folder including initial DevOps automation scripts for Infrastructure as Code (IaC).

**Note:** *Even if you are able to create repositories directly in GitHub, follow [the steps below](#Steps) if your repository will contain code. [See Why...](#why-not-just-create-my-code-repository-through-github)*

## Steps

1. In Azure DevOps, queue the build [Create GitHub Repo](https://dev.azure.com/dow-vsts/Market%20Sell/_build?definitionId=541). Set `RepoName` in the queue build dialog using the following naming convention: `<desired-repo-name>` (use dash instead of spaces). Do not add any variations of a `Dow` prefix to your repo name. Click `Queue`. A new repository will be created for you within the Dow organization.

    **Note:** _The above described naming convention must be followed as otherwise GitHub will not be able to receive status checks from the associated Azure DevOps build pipeline._
1. Create a new build pipeline in Azure DevOps following the steps in [Create Build Pipeline](#create-new-build-pipeline).

### Create New Build Pipeline
1. Make sure you enabled 'New YAML pipeline creation experience' from the preview features in Azure DevOps
1. Go to build pipelines. Click 'New build pipeline'
1. Select code location: GitHub. Select GitHub connection. Select your repository. The content of your build definition file (`azure-pipelines.yml`) should appear in the GUI
1. Click `Run`. The build pipeline will be created and your first build should kick off. Make sure that:
    - The build pipeline follows the naming convention `Dow.<your-repo-name>`
    - The build job partially succeeds (it has a placeholder warning task)
    - The static code scan phase succeeds during your build
    - An artifact is created and includes all content of the `Deploy` directory
1. Go to the list of build pipelines. Select your build pipeline. Click 'Edit'. Click 'Edit in the Visual Designer'. Click on the 'Triggers' section:
    * No need to override the CI trigger. Should be set appropriately in YAML. (Except that batching changes is not currently available in the YAML builds. If you are seeing simultaneous builds on the same branch, you may need to customize this after all, for now.)
    * Enable Pull Request validation
      * **[Important!]** Include filter on master branch
      * Disable 'Build pull requests from forks of this repository'
1. Save build pipeline.

## Q&A

### What if my repository was already created in GitHub?

Applying some of the steps above can be troublesome if done manually, because they need to be done in a specific order. To help automate initializing an existing repo, you can do the following:

1. Work with a repo admin or org owner to disable any master branch protections for the repo. (They will be reactivated again below.)
1. Run the build [Initialize Existing GitHub Repo](https://dev.azure.com/dow-vsts/Market%20Sell/_build?definitionId=657), specifying your existing `RepoName`.
1. Since your `README.md` and possibly other files will be overwritten, you may want to retrieve those files from your git history and update them through the normal pull request process.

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