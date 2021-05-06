**This guide is still Work in Progress!**


### Requirements – Download first:

* The latest [Unity 2019.4 LTS](https://unity3d.com/unity/qa/lts-releases?version=2019.4)

* [Oculus Integration](https://developer.oculus.com/downloads/package/unity-integration-archive/28.0/)

* **Clone** this repo, or **download it as zip** via the green button on the start page, then unpack it.

### Setup:
XXXXX

### Build:
Currently, only builds for the Oculus Quest are supported!

To generate a build manually, open the [build settings](https://docs.unity3d.com/Manual/BuildSettings.html) in Unity 

* 1: Switch the platform to Android
* 2: Select the following settings:
Texture Compressions: ASTC
ETC2 Fallback: 32-Bit
* 3: Click “Build”. Choose a folder where the build should be generated. When the build has finished, it will generate an .apk file, which can be used to install the app on an Oculus Quest, or Oculus Quest 2. For detailed installation instructions, [click here](https://github.com/KlimaVR/CurbVR/wiki/Installing-CurbVR-on-your-device)