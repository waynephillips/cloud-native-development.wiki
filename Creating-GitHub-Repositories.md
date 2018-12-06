## Intro

Although you may be able to create a repository directly in GitHub, [the steps below](#Steps) are highly suggested for repos containing code, because they will both create the repo and initialize it with the following:

* Branch policies on `master` (required for code repositories to enforce a review)
* Default YAML build file with Checkmarx scans (required by Dow policy when deploying to Internet facing locations)
* Default `README.md` and `CONTRIBUTING.md` templates

## Steps

1. In Azure DevOps, queue the build [Create GitHub Repo](https://dev.azure.com/dow-vsts/Market%20Sell/_build?definitionId=541). 
   *  Set `RepoName` in the queue build dialog.

### Helpful Hints

* **Before you edit the YAML file** that's created by this process, you should first create the CI build in Azure DevOps and test it. This will help you avoid YAML syntax issues.

## What if my repository was already created in GitHub?

Applying some of the steps above can be troublesome, because they need to be done in a specific order. You can run the build [Initialize Existing GitHub Repo](https://dev.azure.com/dow-vsts/Market%20Sell/_build?definitionId=657), but it will overwrite your `README.md` file. Once it's complete you can retrieve your README from your git history.