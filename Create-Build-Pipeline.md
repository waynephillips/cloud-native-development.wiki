## Create Build Pipeline in Azure DevOps

1. In Azure DevOps, create a new build pipeline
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