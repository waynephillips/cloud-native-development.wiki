## Create Build Pipeline in Azure DevOps

_Note: The build pipeline needs to have the name `Dow.<repository-name>` to match the GitHub pull request status check._

1. In Azure DevOps, create a new build pipeline
1. Select code location: GitHub. Select GitHub connection. Select your repository. The content of your build definition file (`azure-pipelines.yml`) should appear in the GUI.
1. Click `Run`.
1. **[Important!]** Name: `Dow.<repository-name>`
1. Select YAML build, give your build a name, select `Hosted VS2017` agent pool, and select the `azure-pipelines.yml` file at the root of your repository.
1. Click on the Triggers section of the build
    * No need to override the CI trigger. Should be set appropriately in YAML. (Except that batching changes is not currently available in the YAML builds. If you are seeing simultaneous builds on the same branch, you may need to customize this after all, for now.)
    * Enable PR trigger
      * **[Important!]** Include filter on master branch 
1. Save.