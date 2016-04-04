# PhoneGap Build

> http://build.phonegap.com/

## Table of Contents

1. [Overview](#overview)
1. [Sign Up](#sign-up)
1. [Create and Build a Project](#create-and-build-a-project)
1. [Install the App](#install-the-app)

## Overview

_PhoneGap Build_ is a compiler in the cloud. With _PhoneGap Build_, there's no need to install local SDKs in order to create installable binaries.

This is different from the _PhoneGap Developer App_, which allows you to preview your app on a device (not install it). Although, soon _PhoneGap Build_ will support the _PhoneGap Developer App_!

_Warning: you will need an Android device to easily install apps from _PhoneGap Build_. iOS and Windows Phone devices require signing certifications and unlocking, which requires a developer account or SDK._

## Sign Up

1. Go to http://build.phonegap.com/
1. Click _Register_.
1. Select the _Free plan_.
1. Sign-in with or Register an Adobe ID.

<img src="http://static.michaelbrooks.ca/phonegap-workshop/phonegap-build-header.png" height="350px" />

## Create and Build a Project

1. Click the _Upload a .zip file_ button.
1. Select your downloaded [phonegap-app-pgday](https://github.com/mwbrooks/phonegap-day-workshop-beginner/releases/download/1.0.0/phonegap-app-pgday.zip) app.

    <img src="http://static.michaelbrooks.ca/phonegap-workshop/phonegap-build-1.png" height="350px" />
1. Wait for the upload to complete.
1. Click the _Ready to build_ button.

    <img src="http://static.michaelbrooks.ca/phonegap-workshop/phonegap-build-2.png" height="350px" />
1. Wait for the builds to finish.

    <img src="http://static.michaelbrooks.ca/phonegap-workshop/phonegap-build-3.png" height="350px" />

_iOS will immediately fail. This happens because you have not provided an iOS provisioning profile and signing key. In order to provide these details, you would need a paid Apple Developer account._

## Install the App

__iOS__

Unfortunately, we cannot install the iOS app without uploading the provisioning profile and signing keys.

__Android__

First, you will need to enable apps from outside the Play Store:

1. Open _Settings_
1. Select _Security_
1. Check _Unknown sources_

Next, you will need a QR Code scanner:

1. Try [QR Droid Code Scanner](https://play.google.com/store/apps/details?id=la.droid.qr&hl=en).
1. Now scan the QR Code displayed on _PhoneGap Build_.

__Windows Phone__

You'll need the free Windows SDK in order to install the app onto a device.

1. [Download and install Visual Studio Express](http://www.visualstudio.com/downloads/download-visual-studio-vs#d-express-windows-8).
1. Register your device using the [Windows Phone Developer Registration Tool][reg-tool].
1. Download the app from _PhoneGap Build_
  - Click the Windows Phone icon
1. Run the Windows Phone [Application Deployment Tool][app-deploy]

[reg-tool]: http://msdn.microsoft.com/en-us/library/windows/apps/ff769508(v=vs.105).aspx
[app-deploy]: http://msdn.microsoft.com/en-us/library/windows/apps/ff402565(v=vs.105).aspx#BKMK_tool