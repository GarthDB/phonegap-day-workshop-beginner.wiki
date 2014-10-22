# PhoneGap Desktop App

> http://github.com/hermwong/phonegap-gui

## Overview

The _PhoneGap Desktop App_ is a pre-release of our upcoming OS X and Windows application. It's an excellent alternative to the [PhoneGap CLI](phonegap-cli) because it offers a user interface and does not require dependencies such as [node.js](http://nodejs.org).

Please keep in mind that this is a pre-release. If you experience issues, we'd greatly appreciate a short and sweet [bug report](#report-an-issue).

## Usage

### 1. Download

Download the [latest release](https://github.com/hermwong/phonegap-gui/releases):

- [PhoneGap Desktop for OS X 0.0.9](https://github.com/hermwong/phonegap-gui/releases/download/0.0.9/PhoneGap-Developer-Desktop-0.0.9-mac.zip)
- [PhoneGap Desktop for Windows 0.0.9](https://github.com/hermwong/phonegap-gui/releases/download/0.0.9/PhoneGap-Developer-Desktop-0.0.9-win.zip)

_Unfortunately, there is no Linux build although it is possible. If you're up to it, you could clone the project and get it up and running!_

### 2. Install

1. Extract the download
2. Install the application on OS X
  - drag & drop _PhoneGap.app_ to your _Applications_ folder
3. Install the application on Windows
  - move _PhoneGap.exe_ anywhere you want

### 3. Download the Demo App

If you've already downloaded the [phonegap-app-workshop](#), then you can skip this section.

- Download the [phonegap-app-workshop)(#)
- Extract the download

### 4. Launch the PhoneGap Desktop App

You can now open the application from where you installed it.

### 5. Open the Workshop App

- Click the `+` on the right-panel
- Select _Add existing PhoneGap project..._
- Open the project _phonegap-app-workshop_

### 6. Start the Server

The server should start by default.

![](green server image)

If the server has not started:

- Click the `>` to the right of your app name

### 7. Open the PhoneGap Developer App

- Get your device out
- Open the _PhoneGap_ app on your home screen

### 8. Pairing

At this point, the PhoneGap Desktop App is serving your application and the PhoneGap Developer App is ready to connect to the server.

__On your device__

- Type the IP address displayed by the PhoneGap Desktop App
- Press _Connect_

### 9. Get to Work

You can now go back to the edit and reload workflow that we learned about in the [PhoneGap Developer App](phonegap-developer-app) section.

- Open `www/index.html`
- Edit any content
- Save the file
- See the updates appear on your device

## Report an Issue

If you've reached this section of the _PhoneGap Desktop App_, then you've likely found a bug. We're excited to offer you the _PhoneGap Desktop App_ preview and we know there are plenty of issues. This is an opportunity for you to help us improve the app and leave your own personal mark within the application!

Please submit a brief issue to [hermwong/phonegap-gui/issues](https://github.com/hermwong/phonegap-gui/issues). If possible, please provide a brief outline of how to re-create the bug!

Thanks!