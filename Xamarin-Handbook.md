### Prerequisites
Open Visual Studio Installer and modify your installation. Check the Mobile development with .NET box and press Modify. This will probably take a while, and should not be done on the Dow network. Dow will block the download of the Android SDK, which is crucial for Android development. 
![](https://github.com/ChicagoDMC/development/blob/master/docs/xamarin/images/handbook_vsinstaller.png)


### Android setup 
Emulator setup:
    _Note: This step is optional, but makes it much easier to run the Android emulator._
1. Download [Android Studio](https://developer.android.com/studio/index.html) while off of the Dow network.
2. Open Android Studio and [create a virtual device](https://developer.android.com/studio/run/managing-avds.html#createavd).
3. If your emulator is acting slow, refer to [this guide on configuring hardware acceleration](https://developer.android.com/studio/run/emulator-acceleration.html).

Alternatively, you can develop on a physical device. Learn [how to enable developer options](https://developer.android.com/studio/debug/dev-options.html).


### iOS setup
1. Obtain a mac. 
2. Update XCode to the latest version.
3. Install/Update Visual Studio for Mac to the latest version.
4. [Follow the steps to connect to the mac from your windows machine](https://docs.microsoft.com/en-us/xamarin/ios/get-started/installation/windows/connecting-to-mac/).

Alternatively,  you can develop solely on a mac using VS for Mac. The Android emulator manager does not come installed with VS for Mac, but if you select Tools > Emulator Manager, you can easily download it. 

### UWP Setup

1. Re-evaluate your life by asking yourself why you are developing for UWP with Xamarin.Forms.
2. If you absolutely have to develop for UWP with Xamarin, [follow this guide](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/platform/windows/installation/) for setting up UWP projects.

### Project set up walkthrough
If you've made it this far, congrats! You're finally ready to actually do something. 

1. Open Visual Studio and select File > New > Project. 
![](https://github.com/ChicagoDMC/development/blob/master/docs/xamarin/images/handbook_newproject.png)
2. Select Cross-Platform App as the project type and enter your App name. Verify the location and solution options and press 'OK'.
3. Select a template and the platforms you'd like to develop for. Verify Xamarin.Forms is selected for the UI Technology and .NET Standard is selected for Code Sharing Strategy. Press OK.
![](https://github.com/ChicagoDMC/development/blob/master/docs/xamarin/images/handbook_newproject2.png)
4. Go get a cup of coffee while the project is generated. This can take a couple minutes. ☕️ 
5. You should have a new solution with a project for each selected platform (iOS, Android, etc.) and one shared project, which is where ~95% of your code will be. This project is called the PCL (Portable Class Library). 
6. In the top bar, select whichever platform project you'd like to run. If you've set up your Android emulator, you should see those listed in the drop down next to the selected project. If you've connected to a mac, you should see the available iphone simulators.
![](https://github.com/ChicagoDMC/development/blob/master/docs/xamarin/images/handbook_runandroid.png)
![](https://github.com/ChicagoDMC/development/blob/master/docs/xamarin/images/handbook_runios.png)
7. Run the project. You did it! 🎉 

### Useful nuget packages

[Akavache](https://github.com/akavache/Akavache) - Simple cross-platform caching
    
[PCLStorage](https://github.com/dsplaisted/PCLStorage) - Interact with filesystem

[xLabs](https://github.com/XLabs/Xamarin-Forms-Labs) - Tons of controls, but no longer maintained

[Xamarin.Plugins](https://github.com/jamesmontemagno/Xamarin.Plugins) - Access hardware utilities like GPS, camera, connectivity status, permissions, etc. Also, James Montemagno is THE Xamarin dude, so [check out his blog](https://montemagno.com/tag/xamarin-forms/).

[Rg.Plugins.Popup](https://github.com/rotorgames/Rg.Plugins.Popup) - Popup page control

[Cdmc.Xamarin.Controls](https://github.com/ChicagoDMC/xamarin-controls) - Several simple controls developed by and for the Cdmc.
    
### Troubleshooting common issues

**Most common issues**

The following steps should be attempted when facing any issue, before troubleshooting further:

1. Clean the solution
2. Delete the bin & obj folders from all projects
3. Close Visual Studio
4. Open the project again and rebuild.

These steps solve about 50% of build issues.

**I can't connect to the mac!**

1. Verify both machines are on the same network.
2. Open a terminal on the mac and enter ipconfig. Find the mac's IP address
3. Manually connect to the mac's IP address.

### Links