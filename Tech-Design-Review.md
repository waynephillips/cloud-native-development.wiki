# Tech Design Review
To complete a Tech Design Review follow the steps listed below
1. Clone this repo to your workstation if you haven't already
```
git clone https://github.com/ChicagoDMC/development.git
```
2. Navigate into the tech designs folder
```
cd docs\tech_designs
```
3. Copy your tech design document and a image of your diagram so that it can be shown in the wiki without the need to download a copy. They should be named: 
```
[ApplicationName]-TechDesignDiagram
```
4. Create a branch to include your changed
```
git checkout -b [ApplicationName]
```
5. Add the files to staging area
```
git add .
```
6. Commit your changes
```
git commit -m 'Added design diagram for [ApplicationName] 
```
7. Push your changes to the remote
```
git push -u origin [ApplicationName]
```
8. Navigate to the code section of this repo https://github.com/ChicagoDMC/development.  You should see a green "Compare & pull request" button for the branch that you just pushed.  Click that button or if not you can click the "New pull request" button next to the branch drop down
9. Add a comment to your commit, assign @ChicagoDMC/DevOps, @ChicagoDMC/development-doc-maintainers, and @ChicagoDMC/waynephillips as the reviews and click Create pull request. (If you are still working on your diagram feel free to add WIP to the title until you are ready for it to be reviewed)
10. If changes are requested on your design, make the changes locally and then repeat steps 5-7 to add your new changes to the open pull request.
11. After your pull request has been approved you can click the Merge Pull request to merge your code into the master branch.  After the merge is complete you can click the button to delete your branch (there is no need to keep it anymore).
12. Add your Tech Design Diagram to the [Tech Design Diagram](https://github.com/ChicagoDMC/development/wiki/Tech-Design-Diagram) page
```
## [Application Name]
![Tech Design Diagram](https://github.com/ChicagoDMC/development/blob/master/docs/tech_designs/[ApplicationName]-TechDesignDiagram.png)
