# Debugging an Application

> Web Inspector all the way!

## Table of Contents

1. [Remote Web Inspector](#remote-web-inspector)
1. [Weinre](#weinre)

There are two popular techniques used to debug an application.

## Remote Web Inspector

When you compile the application yourself, you can use Safari's Remote Web Inspector. Unfortunately, this will not work with the _PhoneGap Developer App_ or _PhoneGap Build_, although we are investigating options to add this!

You can follow [Holly Schinsky's Development Workflow video](http://devgirl.org/2013/06/12/my-development-workflow-for-phonegap-ios-apps/) to learn how to setup and use Remote Web Inspector.

## Weinre

The good ol'fallback in a node library called Weinre. It's a limited implementation of Remote Web Inspector that will work on any browser... not just Webkit.

1. Install Weinre:

        $ sudo npm install -g weinre

1. Run Weinre:

        $ weinre

1. Add the following script to `www/index.html`:

        <script src="http://localhost:8080/target/target-script-min.js#anonymous"></script>

1. Serve and pair the app with the _PhoneGap Developer App_.
1. Open your browser to http://localhost:8080/client/#anonymous
1. Start debugging!