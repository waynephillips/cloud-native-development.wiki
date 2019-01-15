# Reference
[Device Provisioning Guide](https://docs.microsoft.com/en-us/xamarin/ios/get-started/installation/device-provisioning/index)

# Types of Distribution
You can distribute an iOS app multiple ways:
1. App Store (for public-facing apps) - External distribution which requires approval by Apple. Formal approval process can take 3-14 days.
2. In-House Distribution - Internal distribution not through App Store, with no limit to # of users. 
3. Adhoc Distribution - Internal distribution or distribution through App Store without Apple approval, limited to 100 registered devices.

# How We Distribute
Most commonly, we use In-House Distribution and upload our signed IPA's to MobileIron or Intune. These are both internal Dow systems to distribute apps. Please follow these steps:
1. On a Mac, login to the [Apple Developer Portal](https://developer.apple.com/account/ios/certificate/) and navigate to the certificates page. You should see the list of iOS certificates. Download one or both of the iOS Distribution certificates and install on your machine. You may need to copy the corresponding private key onto your computer. Ask around to see if anyone else has it. It's possible your machine already has the certificate and private key, since we all share the macs.
2. In the Apple Developer portal, click App IDs, and then the + button to create a new app ID. The name specified should be unique. The bundle name should be in the form of: com.dow.yourapp . Select any App Services your app requires, and click the continue button. 
3. Click on the Distribution tab under the Provisioning Profiles heading, and then the + button to create a new provisioning profile. Select In House and press Continue. Select the App ID created in step 2 and press Continue. Select the certificate installed in Step 1 and press Continue. Enter a unique name for the profile and press Generate. Download the profile and double click to install it. 
4. You may need to re-start XCode & Visual Studio in order for the profile to show up. In Visual Studio, right click on the iOS project and select Properties. Click the iOS Bundle Signing tab. Select Ad-Hoc for the configuration, and select Manual Provisioning. Select Distribution for the signing identity. You should see your newly created provisioning profile in the drop down list. Select it.
5. Click the iOS Manifest tab and open the dedicated manifest editor. Make sure your bundle identifier matches the one specified in step 2.