In Azure DevOps, queue the build [Create GitHub Repo](https://dow-vsts.visualstudio.com/Market%20Sell/_build/index?definitionId=541). Set `RepoName` in the queue build dialog.

When it completes, a GitHub repository will be created with: 

* Branch policies set on master 
* VSTS YAML build file created with Checkmarx scan 
* A default README.md file 
* CODEOWNERS file 

You should then create the CI build in Azure DevOps, prior to editing the YAML build file.