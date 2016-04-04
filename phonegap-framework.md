# PhoneGap Framework

> http://phonegap.com/

## Table of Contents

1. [The Project](#1-the-project)
1. [PhoneGap CLI](#2-phonegap-cli)
1. [PhoneGap Desktop App](#3-phonegap-desktop-app)
1. [PhoneGap Developer App](#4-phonegap-developer-app)
1. [PhoneGap Build](#5-phonegap-build)
1. [PhoneGap Enterprise](#6-phonegap-enterprise)

While PhoneGap does not have a formal SDK, you can consider the following five
components to make up the software developer environment.

## 1. The Project

PhoneGap projects are Apache Cordova projects.

You may be disappointed to hear that, but trust me when I say that's a feature not a bug. In the very beginning, PhoneGap made the decision to consume Apache Cordova, contribute as much as possible back into Apache Cordova, and take on the tasks that Apache Cordova could not.

```
my-app/             # the project called "My App"
|____ hooks/        # task hooks for power-users
|____ platforms/    # native platform projects
|____ plugins/      # your installed plugins
|____ www/          # your web app
|____ .cordova/     # deprecated configuration directory
|____ config.xml    # App configuration settings
```

__my-app/__

The name of your PhoneGap project. It's usually created by running:

    $ phonegap create my-app

__my-app/hooks/__

Inspired by Git hooks, this is a directory where you can write custom scripts
to be invoked before and/or after a PhoneGap CLI command.

__my-app/platforms/__

Home to each native platform's project files. When you add iOS as a platform,
you will see `my-app/platforms/ios` and likewise Android will produce
`my-app/platforms/android`.

An often debated topic is whether to check the native platforms into version
control. Ultimately, Apache Cordova wants to treat the native projects as
build artifacts, but that vision hasn't arrived yet. My recommendation is to
add the native projects to version control, but ignore the `www/` within
each native project. The [phonegap/phonegap-app-developer](https://github.com/phonegap/phonegap-app-developer/blob/master/.gitignore)
has a great `.gitignore` file that defines these file paths.

__my-app/plugins/__

Each installed PhoneGap plugin will be added to this directory and then installed
to each native platform project. When you add a new platform, it will immediately
have the plugins installed using this directory as the source.

__my-app/www/__

Home to your thick-client web app that will be compiled into the hybrid app.
At the very least, you should have an `index.html` in here.

__my-app/.cordova/__

Apache Cordova configuration information is stored in this directory. Apache
Cordova is starting to phase this directory out and soon PhoneGap will also
remove it.

__my-app/config.xml__

App configuration information that allows you to customize the packaged native app.
You can learn more about the [config.xml settings](http://cordova.apache.org/docs/en/5.0.0/config_ref_index.md.html) from the Apache Cordova documentation.

## 2. PhoneGap CLI

The PhoneGap Command-line Interface (CLI) is a command-line tool for Windows,
OS X, and Linux that allows you to create, build, and install PhoneGap apps.
It's the main tool used to develop PhoneGap applications and can be integrated
into your own build-chain, such as Grunt, Gulp, Make, Rake, or Ant.

<img src="http://static.michaelbrooks.ca/phonegap-workshop/phonegap-cli.png" height="350px" />

## 3. PhoneGap Desktop App

Everyone does not love the command-line. The PhoneGap Desktop App is a graphical user interface version of the PhoneGap CLI.

That sounds great and all, but it's a young project that is still in pre-release.
You can expect bugs, lacking features, and more bugs. Regardless, it's a nice
change from the dark world of the command-line and you should give it a shot!

<img src="http://static.michaelbrooks.ca/phonegap-workshop/phonegap-desktop-promo.png" height="225px" />

## 4. PhoneGap Developer App

As the latest addition to the PhoneGap family, the PhoneGap Developer App is
an Android, iOS, and Windows Phone application that enables on-device prototyping
of your PhoneGap apps. By pairing the application with your PhoneGap CLI or
PhoneGap Desktop app, you can immediately start developing without installing
SDKs or compiling code.

You can read more about the PhoneGap Developer App at http://app.phonegap.com/

<img src="http://static.michaelbrooks.ca/phonegap-workshop/phonegap-developer-app.png" height="350px" />

## 5. PhoneGap Build

Best thought of as the compiler in the cloud, PhoneGap Build will bundle your web project into installable and code-signed iOS, Android, and Windows Phone projects.

<img src="http://static.michaelbrooks.ca/phonegap-workshop/phonegap-build-header.png" height="350px" />

## 6. PhoneGap Enterprise

Similar to [Star Trek's USS Enterprise](http://en.wikipedia.org/wiki/Starship_Enterprise), PhoneGap Enterprise is an massive vehicle that few get to board. It's a component of the [Adobe Marketing Cloud](http://www.adobe.com/ca/marketing-cloud.html) and enables teams to create and package mobile apps using the [Adobe Experience Manager](http://www.adobe.com/ca/marketing-cloud/enterprise-content-management.html).

<img src="http://static.michaelbrooks.ca/phonegap-workshop/adobe-marketing-cloud.png" height="350px" />