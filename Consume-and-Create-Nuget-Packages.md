# What is NuGet?
> NuGet is the package manager for .NET. The NuGet client tools provide the ability to produce and consume packages. The NuGet Gallery is the central package repository used by all package authors and consumers.

_https://www.nuget.org/_

> An essential tool for any modern development platform is a mechanism through which developers can create, share, and consume useful code. Often such code is bundled into "packages" that contain compiled code (as DLLs) along with other content needed in the projects that consume these packages.

_https://docs.microsoft.com/en-us/nuget/what-is-nuget_

# Consume CDMC NuGet Package
## Adding to Project
There are multiple ways to download NuGet packages and they can all be found [here](https://docs.microsoft.com/en-us/nuget/consume-packages/ways-to-install-a-package).  But, for these instructions we are going to use the [Package Manager UI (Visual Studio)](https://docs.microsoft.com/en-us/nuget/quickstart/install-and-use-a-package-in-visual-studio) because it is a very easy to use interface.
1. In Solution Explorer, right-click **Dependencies** and choose **Manage NuGet Packages**
_image_
2. Now you need to add the CDMC-Code-Share package feed.  Click on the gear in the upper righthand corner of the window. 
3. Click the green plus button to add a new package source.
_image_
4. Enter https://dow-vsts.pkgs.visualstudio.com/_packaging/CDMC-Code-Share/nuget/v3/index.json
for the Source and for the name.
5. Click Update to update the new package
6. Click ok to close the window
_image_
7. Now you can browse the packages that are in the CMDC-Code-Share feed.  Simply select CDMC-Code-Share in the package source
8. Select the package that you are interested in
9. Click install to include the package into your project
_image_

## Including in Build
If your project is using VTS to build the project and release to Azure, then you must add/confirm that the CDMC-Code-Share package feed is included.
1. In the donet restore or NuGet restore step of your build select the **Feed(s) I select here** option and then select the **CDMC-Code-Share**
_image_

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
_nuget_12_

## Manual Package
To manually publish your package to the CDMC-Code-Share feed you can follow the steps below:

### Create package
1. First you have to configure the package properties.  Select the **Project > Properties** menu command, then select the **Package** tab.
2. Fill out all of the information that you can. You can check the **Generate NuGet package on build** checkbox if you wish to have the package rebuilt every time you build the project
_image_
3. Set the configuration to **Release**
4. Right click the project in **Solution Explorer** and select the **Pack** command
_image_
5. Visual Studio builds the project and creates the .nupkg file. Examine the **Output** window for details (similar to the following), which contains the path to the package file. Note also that the built assembly is in ```bin\Release\netstandard2.0``` as befits the .NET Standard 2.0 target.
_image_

### Publish Package
#### Acquire your API key
1. Sign into your VSTS account and then go to the security section under your profile.
_image_
2. Click the **Add** button in the middle of the screen.
3. Add a description to your token and click the **Create Token** button at the bottom
_image_
4. Copy the token now and keep it in a secure place as after you navigate away from the window you won't be able to access it again.
_image_

#### Publish with nuget push

