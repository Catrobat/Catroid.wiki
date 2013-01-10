## Read me first!

This might not work with the most recent version (it's more of a gimmick, rather than a supported feature)!

**NOTE** This is ***NOT*** supported anymore! Please refer to [this guide](Catroid-without-Android-device) instead.


## Introduction

With the Catroid Native PC Player its possible to execute the Catroid Stage without a real device. ~~The Catroid Stage can not be executed on the Android emulator, because the emulator does not support OpenGL 2.0.~~


## Details
This is a step by step instruction how to execute the Stage on a Desktop PC. 

* Set up the Catroid environment as usual (install (Eclipse with Android Developer Tools)[http://developer.android.com/sdk/index.html])
* Switch to the [NativeDesktop branch](https://github.com/Catrobat/Catroid/tree/NativeDesktop)
* Go to File &rarr; Import &rarr; Existing Projects into Workspace
* Choose the catroid folder in the workspace
* Choose the new catroidNativeDesktop Project
* Now the catroidNativeDesktop Project should appear in the Package Explorer
* Copy the Catroid program you like to execute in the root of the catroidNativeDesktop eclipse project. A      Catroid Program named *catrun* is still in there.
* Right click on the *NativeDesktop.java* in the *src* folder, choose Run As &rarr; Run Configurations &rarr; Arguments
* In the Program arguments enter the name of the Catroid project you like to execute (e.g. *catrun* for the demo Catroid program)
* Click run

The Native Desktop is still in an experimental State. Because of that, the code is not in the master, but in another branch named **NativeDesktop**.