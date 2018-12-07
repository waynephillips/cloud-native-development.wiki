## Intro

Even if you're able to create repositories directly in GitHub, follow [the steps below](#Steps) if your repository will contain code. [[See Why](#Why-not-just-create-my-code-repository-through-GitHub?)]

## Steps

1. In Azure DevOps, queue the build [Create GitHub Repo](https://dev.azure.com/dow-vsts/Market%20Sell/_build?definitionId=541). 
   *  Set `RepoName` in the queue build dialog.
1. To help prevent YAML syntax issues, you should immediately continue with the [next step in the Project Startup (creating the Build)](create-build-definition) before editing the YAML file that is generated in the step above.

---

## Q&A

### Why not just create my code repository through GitHub?

These steps do the following:
* Add `README.md` and `CONTRIBUTING.md` templates to help with standardization across our projects.
* Set the branch policies on `master` to require:
  * Code reviews through Pull Requests
  * Ensure the code builds and runs all required tests successfully (Checkmarx, unit testing, etc)
* Create the default YAML build file with Checkmarx scans, which are required by Dow policy when deploying to Internet facing locations. The YAML file can be difficult to setup after the branch policies are applied. (due to YAML syntax issues, GitHub endpoint authorization, etc.)

### What if my repository was already created in GitHub?

Applying some of the steps above can be troublesome, because they need to be done in a specific order. You can run the build [Initialize Existing GitHub Repo](https://dev.azure.com/dow-vsts/Market%20Sell/_build?definitionId=657), but it will overwrite your `README.md` file. Once it's complete you can retrieve your README from your git history.