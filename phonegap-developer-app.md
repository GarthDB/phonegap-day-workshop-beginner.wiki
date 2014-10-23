# PhoneGap Developer App

> http://app.phonegap.com/

## Overview

The PhoneGap Developer App allows to develop locally and instantly preview
your app on your device. This is often called _on-device prototyping_.

Before the PhoneGap Developer App existed, you had to compile and install your
app in order to see your latest changes. This meant you had to install the
platforms' SDKs and either use the simulator or setup your signing keys.
Thankfully, the PhoneGap Developer App removes this distraction and allows
you to start development immediately!

Oh! It's also an entirely open source project available at
[phonegap/phonegap-app-developer](http://github.com/phonegap/phonegap-app-developer).

## Limitations

There are a few limitations to the PhoneGap Developer App.

First, it's purely for development. A production app will need to be properly
compiled and signed in order to submit to the app stores.

Second, it does not support Remote Web Inspector debugging, although this is a
planned feature.

Third, it does not support third-party plugins, although this is also on our
roadmap.

## Install

1. Grab your device (phone or tablet).
1. Open your _AppStore_, _Play Store_, or _Windows Store_.
1. Install the _PhoneGap Developer App_.

It works on Android, iOS, and Windows Phone 8 phones and tablets.

## Usage

The idea is simple: pair the _PhoneGap CLI_ with the _PhoneGap Developer App_.

### On your computer

1. Open your terminal.
1. Navigate to the `my-app` project [that you created](phonegap-cli#2-create-a-project).

        $ cd path/to/my-app/

1. Run the server command to start a local web server:

        $ phonegap serve

Putting all of those commands together, it would look like:

```bash
$ cd path/to/my-app
$ phonegap serve
[phonegap] starting app server...
[phonegap] listening on 10.0.1.3:3000
[phonegap]
[phonegap] ctrl-c to stop the server
```

### On your device

1. Open the _PhoneGap_ app.
1. Enter the IP address displayed on your terminal (e.g. `10.0.1.3:3000`).

## Workflow

The workflow is quite natural. As you change files in `my-app/www`, your device
will instantly update with the latest changes.

You can navigate with two hidden gestures:

- _Three-finger_ tap the screen to force an update.
- _Four-finger_ tap the screen to navigate back to the home screen.

## Try it out

1. Open `my-app/www/index.html` in your favourite text editor

2. Change:

```html
<h1>PhoneGap</h1>
```

To:

```html
<h1>PhoneGap Workshop</h1>
```

3. Save the file

4. Watch your device immediately update.
