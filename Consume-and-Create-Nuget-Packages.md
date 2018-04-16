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

