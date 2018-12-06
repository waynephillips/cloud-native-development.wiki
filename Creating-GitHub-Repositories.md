## Intro

Although you may be able to create a repository directly in GitHub, these steps are highly suggested, because they will simplify the following steps:

* Setting branch policies on `master` (required for code repositories to enforce a review)
* Create a default YAML build file with Checkmarx scans (required by Dow policy when deploying to Internet facing locations)
* Create the `README.md` template

**If the repository has already been created:** Applying some of the steps above can be troublesome, because they need to be done in a specific order. You can run the build [Initialize Existing GitHub Repo](https://dow-vsts.visualstudio.com/Market%20Sell/_build?definitionId=657), but it will overwrite your `README.md` file. Once it's complete you can retrieve your README from your git history.

## Steps

1. In Azure DevOps, queue the build [Create GitHub Repo](https://dow-vsts.visualstudio.com/Market%20Sell/_build/index?definitionId=541). 
   *  Set `RepoName` in the queue build dialog.

### Helpful Hint

Before you edit the YAML file that's created by this process, you should first create the CI build in Azure DevOps and test it. This will help you avoid YAML syntax issues.