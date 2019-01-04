## Create Build Pipeline in Azure DevOps

_Note: This build needs to have the name `<repository-name> CI` to match the GitHub pull request status check._

1. In Azure DevOps, create a new build
2. Set Sources to GitHub, with default branch set to 'master'
3. **[Important!]** Name: `<repository-name> CI`
4. Select YAML build, and select the `.vsts-ci.yml` file at the root of your repository.
5. Click on the Triggers section of the build
    * No need to override the CI trigger. Should be set appropriately in YAML. (Except that batching changes is not currently available in the YAML builds. If you are seeing simultaneous builds on the same branch, you may need to customize this after all, for now.)
    * Enable PR trigger
      * **[Important!]** Include filter on master branch 
6. Save.