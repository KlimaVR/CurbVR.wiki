#### Important notes

At the moment, only the **Oculus Quest** and **Oculus Quest 2** are supported. If you want to work with us to bring the app to other devices, feel free to contact us at KlimaVR@protonmail.com.

We can only provide manual installation of the app at the moment, but we aim to release the app in the Oculus Lab App Store.

***

### Setup your device to allow installations from unknown sources

Before you can install the app, the Oculus device must have the developer mode enabled. For further information on how to do that, click [here](https://developer.oculus.com/documentation/native/android/mobile-device-setup/)

### Installing the app on the devices.

Download the latest release .apk file of the app here. We recommend to use Sidequest to install the app on the device. More information about this process can be found [here](https://www.youtube.com/watch?v=RoIXxIfRNTw)

You can also use the Android Debug Bridge (ADB) to install the app. This process is more complicated but doesn't require you to install another app. Download the [ADB](https://developer.android.com/studio/releases/platform-tools), unzip it, navigate into the unzipped folder with your command line and connect your device with your PC. Enter `adb devices` into the commandline, and authorise your PC inside your Quest headset. After that, move your downloaded CurbVR.apk file into the folder where adb is located and enter `adb install CurbVR.apk`. This will install the App to your device.

### Finding the app on your device
Finding the app inside your home menu is a bit tricky, as it will not be shown on your home page. Instead, navigate into your library, and there should either be a selection bar on your left side, or a dropdown menu, where you can choose "Unknown sources". If you can't find "Unknown Sources", please restart your device. After you've selected this option, the app should appear as "com.KlimaVR.CurbVR".