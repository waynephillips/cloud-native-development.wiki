1. Create a feature branch.
1. Create a pull request (PR).
1. Add your initial application project and push the changes. Pushing changes to the feature branch should automatically trigger a PR build at this point.
1. Edit build definition file `.vsts-ci.yml` to add any necessary build steps specific to your application project. It is strongly suggested that you first create a build pipeline directly in Azure DevOps using one of the built-in templates to experiment with the build steps and quickly customize them using the GUI. Once you're sure that you have the desired build pipeline, copy-paste the YAML content from Azure DevOps to the `.vsts-ci.yml` file. Push your changes.
    
    **Note:**  *Make sure you don't remove the publishing step of the `/deploy` directory and the mandatory static code analysis phase from the `.vsts-ci.yml` file.*
1. Once done, request peer review in the PR and merge to master to persist changes.