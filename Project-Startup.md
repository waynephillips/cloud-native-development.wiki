Here are some steps for quickly starting up a new development project.

# Create GitHub Repository

In VSTS, queue the build [Create and Initialize GitHub Repo](https://dow-vsts.visualstudio.com/Market%20Sell/_build/index?context=allDefinitions&path=%5C&definitionId=325). Set `RepoName` in the queue build dialog.

When it completes, a GitHub repository will be created with: 

* Branch policies set on master 
* VSTS YAML build file created with Checkmarx scan 
* A default README.md file 
* CODEOWNERS file 

You should then create the CI build in VSTS, prior to editing the YAML build file.

# Create VSTS build

Note: This build needs to have a specific name to match the GitHub pull request status check.

1. Create build in VSTS
2. Set Sources to GitHub, with default branch set to 'master'
3. **[Important!]** Name: `<repository-name> CI`
4. Select YAML build, and select the `.vsts-ci.yml` file at the root of your repository.
5. Click on the Triggers section of the build
    * No need to override the CI trigger. Should be set appropriately in YAML. (Except that batching changes is not currently available in the YAML builds. If you are seeing simultaneous builds on the same branch, you may need to customize this after all, for now.)
    * Enable PR trigger
      * **[Important!]** Include filter on master branch 
6. Save

# Next Steps

You will then be able to clone the repository locally, add your project files, and update the YAML build steps for your build definition.
