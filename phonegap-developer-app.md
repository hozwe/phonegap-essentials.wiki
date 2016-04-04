# PhoneGap Developer App

> http://app.phonegap.com/

<img src="http://static.michaelbrooks.ca/phonegap-workshop/phonegap-developer-app.png" height="350px" />

## Table of Contents

1. [Overview](#overview)
1. [Limitations](#limitations)
1. [Install](#install)
1. [Usage](#usage)
1. [Workflow](#workflow)
1. [Try it out](#try-it-out)
1. [Try Another App](#try-another-app)
1. [Hosted App](#hosted-app)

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

<img src="http://forms.phonegap.com/uploads/blog/2014-04/phonegap-developer-app-pairing.png" height="350px" />

## Workflow

The workflow is quite natural. As you change files in `my-app/www`, your device
will instantly update with the latest changes.

You can navigate with two hidden gestures:

- _Three-finger_ tap the screen to navigate back to the home screen.
- _Four-finger_ tap the screen to force an update.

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

5. When you're done, remember to stop the server with `CTRL+C`.

## Try Another App

Now that you've got the _Hello World_ up and running, let's imagine that you want to collaborate on an application! In this case, we are going to use the application that will be built in the _Advanced_ and _God Mode_ workshops!

1. [Download the phonegap-app-pgday project](https://github.com/mwbrooks/phonegap-day-workshop-beginner/releases/download/1.0.0/phonegap-app-pgday.zip).
1. Extract the project.
1. Open your Terminal.
1. Navigate to the `phonegap-app-pgday` directory.
1. Type `$ phonegap serve`.
1. Pair your _PhoneGap Developer App_ with the CLI.
1. And preview the app! You can type `b` in the search to filter the people.

_Note: If you receive the error `[error] listen EADDRINUSE` then you already have a server running. Open your terminal and press the key combination `CTRL+C` to stop the server._

## Hosted App

If you're having trouble running the CLI, then try connecting your app to:

http://phonegap-workshop.herokuapp.com