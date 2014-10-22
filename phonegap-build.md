# PhoneGap Build

> http://build.phonegap.com/

## Overview

PhoneGap Build is a compiler in the cloud. With PhoneGap Build, there's no need to install local SDKs in order to create installable binaries.

This is different from the PhoneGap Developer App, which allows you to preview your app on a device, but not actually install the app onto the device. Although, soon PhoneGap Build will support the PhoneGap Developer App!

_Warning: you will need an Android device to easily install apps from PhoneGap Build. iOS and Windows Phone devices require signing certifications and unlocking, which requires a developer account._

## Sign Up

- Go to http://build.phonegap.com/
- Click _Register_
- Select the _Free plan_
- Sign-in with or Register an Adobe ID

## Create and Build a Project

- Click the _Upload a .zip file_ button
- Select the downloaded [phonegap-app-workshop](#)
- Wait for the upload to complete
- Click the _Ready to build_ button

iOS will immediately fail. This happens because you have not provided an iOS provisioning profile and signing key. In order to provide these details, you would need a paid Apple Developer account.

## Install the App

__iOS__

Unfortunately, we cannot install the iOS app without uploading the provisioning profile and signing keys.

__Android__

TODO add info on unlocking device and scanning QRCode

__Windows Phone__

You'll need the free Windows SDK in order to install the app onto a device.

- Download and install [Visual Studio Express](http://www.visualstudio.com/downloads/download-visual-studio-vs#d-express-windows-8)
- Register your device with [TODO](#)
- Download the app from PhoneGap Build
  - Click the Windows Phone icon
- Run the Windows Phone [Deployment Tool](#TODO)