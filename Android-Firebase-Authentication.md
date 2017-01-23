# Android Firebase Authentication

## Generate a keystore file
1. Open Build>Generate Signed APK...
1. Select the option to create a new keystore
1. Choose a path to place your keystore file and name it
1. Follow this structure for naming ![](https://i.stack.imgur.com/SjcOa.png)
1. Upon creation of your new keystore file, cancel the process of generating a signed apk.

## Add keystore file to project
1. Add the keystore you’ve generated to the root directory of your android project
1. Go to File>Project Structure and select app from the Modules section on the left
1. Select the Signing tab and add the keystore file you generated earlier to the project. Give it an appropriate name
1. Select the Build Types tab and select the keystore you’ve added as the Signing Config for both debug and release types

## Create android project in firebase console
1. Go to the [Firebase console](https://console.firebase.google.com)
1. Create an account and sign in
1. Create a new project
1. Choose the option to add firebase to your android app
1. For the package name, supply the applicationId. Provide your SHA1 and follow any further instructions in the Firebase console


## Open android project and grab information required by Firebase
![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTKUUTudcmOHf_ldLffFV_x7DbUNXXrkcaPiO6Zb3yS-IBq6NHW)

1. Follow directions to open or start new android studio project
1. From the navigation bar with Android mode selected, open the build.gradle for Module: app
1. Take note of the applicationId
1. Open the Gradle menu on the right side of Android Studio![](https://lh3.googleusercontent.com/colsG6t_CS3hqOpNBSZChRfSoF68LPDKk5pmFMmwQh1OHL7i477Lf_wskd-fObS28iDUQg=s85)
1. Expand MyProject>MyProject (root)>Tasks>android
1. Double-click signingReport to generate a signing report
1. Take note of the SHA1 that is displayed as part of the gradle signing report at the bottom of the screen in the Run tab

## Additional notes
Developers will need both the google-services.json and the keystore in the right directories in their project files for the build to work properly.

google-services.json goes in MyAndroidApplication/app/  
The keystore file goes in MyAndroidApplication/

The google-services.json file can be downloaded at any time from the Firebase console  
The keystore file must be distributed to each developer.