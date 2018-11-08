# What is NuGet?
> NuGet is the package manager for .NET. The NuGet client tools provide the ability to produce and consume packages. The NuGet Gallery is the central package repository used by all package authors and consumers.

_https://www.nuget.org/_

> An essential tool for any modern development platform is a mechanism through which developers can create, share, and consume useful code. Often such code is bundled into "packages" that contain compiled code (as DLLs) along with other content needed in the projects that consume these packages.

_https://docs.microsoft.com/en-us/nuget/what-is-nuget_

# Consume CDMC NuGet Package
## Adding to Project
There are multiple ways to download NuGet packages and they can all be found [here](https://docs.microsoft.com/en-us/nuget/consume-packages/ways-to-install-a-package).  But, for these instructions we are going to use the [Package Manager UI (Visual Studio)](https://docs.microsoft.com/en-us/nuget/quickstart/install-and-use-a-package-in-visual-studio) because it is a very easy to use interface.
1. In Solution Explorer, right-click **Dependencies** and choose **Manage NuGet Packages**
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/nuget/nuget_1.PNG)

2. Now you need to add the CDMC-Code-Share package feed.  Click on the gear in the upper righthand corner of the window. 
3. Click the green plus button to add a new package source.
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/nuget/nuget_2.PNG)

4. Enter https://dow-vsts.pkgs.visualstudio.com/_packaging/CDMC-Code-Share/nuget/v3/index.json
for the Source and CDMC-Code-Share for the name.
5. Click Update to update the new package
6. Click ok to close the window
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/nuget/nuget_3.PNG)

7. Now you can browse the packages that are in the CMDC-Code-Share feed.  Simply select CDMC-Code-Share in the package source
8. Select the package that you are interested in
9. Click install to include the package into your project
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/nuget/nuget_4.PNG)

## Including in Build
If your project is using VTS to build the project and release to Azure, then you must add/confirm that the CDMC-Code-Share package feed is included.
1. In the donet restore or NuGet restore step of your build select the **Feed(s) I select here** option and then select the **CDMC-Code-Share**
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/nuget/nuget_5.PNG)

# Create Nuget Package

## CI Package Creation in VSTS
_Eventually this will be scripted out when a new repo is created for the purpose of creating a package_

To publish a new package to the CDMC-Code-Share feed each time you make a commit to master, follow the steps below:
1. Navigate to VSTS and locate the [NuGetPackages](https://dow-vsts.visualstudio.com/Market%20Sell/_build/index?_a=allDefinitions&path=%5CNuGetPackages%5C) directory.
2. Add a new build.
  * Source: GitHub
  * Repository: ChicagoDMC/[RepoName] _you might have to click the ... and select **Load all repositories**_
  * Default branch for manual and scheduled builds: master
  * Click **Continue**
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/nuget/nuget_12.PNG)

3. Select the ASP.NET Core template _we will have to modify the tasks, but it gives us a good starting point_
4. For the process select **Hosted VS2017**.  You can leave the parameters if you have a test project as well.
![](https://github.com/ChicagoDMC/development/blob/nuget_Documentation/docs/images/nuget/nuget_13.PNG)

5. Add a new PowerShell Script (Replace [projectname] with the name of your project)
_This script will get the build id from the project properties_
  * **Type:** Inline Script
  * **Inline Script:** ```$ProjTxt = gc "[projectname].csproj"
$PackageVerPrefix = ($ProjTxt | Select-String "<Version>") -replace "<Version>","" -replace "</Version>","" -replace " ",""
$PackageVersion = "$PackageVerPrefix.$($env:BUILD_BUILDID)"
Write-Output "##vso[task.setvariable variable=PackageVersion;]$PackageVersion" ```
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/nuget/nuget_14.PNG)

6. Leave the restore task as is
7. Leave the build task as is
8. Leave the test task if you have a test project
9. We are going to change this task to the pack task.
  * **Display Name:** Pack
  * **Command:** Pack
  * Leave path, configuration, and package folder as is
  * Expand Pack options and change the Automatic package versioning to *Use an environment variable*
  * **Environment variable:** ```PackageVersion```
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/nuget/nuget_15.PNG)

10. Add a new .Net Core Task for the nuget push
  * **Display Name:** Nuget Push
  * **Command:** nuget push
  * **Target feed:** CDMC-Code-Share
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/nuget/nuget_16.PNG)

11. Delete the **Publish Artifact** task
12. Go to the **Triggers** tab and select **Enable continuous integration**
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/nuget/nuget_17.PNG)

13. Save your build

### Update Package Version
To update the SemVer number of your package simply open up the **Package** tab of your project and update the **Package version**.  The powershell script will scrap that number from there and use that as our package version and add the current build number to the end.
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/nuget/nuget_18.PNG)

## Manual Package
To manually publish your package to the CDMC-Code-Share feed you can follow the steps below:

### Create package
1. First you have to configure the package properties.  Select the **Project > Properties** menu command, then select the **Package** tab.
2. Fill out all of the information that you can. You can check the **Generate NuGet package on build** checkbox if you wish to have the package rebuilt every time you build the project
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/nuget/nuget_6.PNG)

3. Set the configuration to **Release**
4. Right click the project in **Solution Explorer** and select the **Pack** command
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/nuget/nuget_7.PNG)

5. Visual Studio builds the project and creates the .nupkg file. Examine the **Output** window for details (similar to the following), which contains the path to the package file. Note also that the built assembly is in ```bin\Release\netstandard2.0``` as befits the .NET Standard 2.0 target.
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/nuget/nuget_8.PNG)

### Publish Package
#### Acquire your API key
1. Sign into your VSTS account and then go to the security section under your profile.
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/nuget/nuget_9.PNG)

2. Click the **Add** button in the middle of the screen.
3. Add a description to your token and click the **Create Token** button at the bottom
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/nuget/nuget_10.PNG)

4. Copy the token now and keep it in a secure place as after you navigate away from the window you won't be able to access it again.
![](https://github.com/ChicagoDMC/development/blob/master/docs/images/nuget/nuget_11.PNG)

#### Publish with nuget push
1. Navigate to where the .nupkg file was created
2. Run the following command
```
dotnet nuget push [nupkg file name] -k [API Key] -s https://dow-vsts.pkgs.visualstudio.com/_packaging/CDMC-Code-Share/nuget/v3/index.json
```
