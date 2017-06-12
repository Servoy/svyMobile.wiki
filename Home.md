Welcome to the svyMobile wiki!

This wiki provides comprehensive documentation for using the **svyMobile ** sample, which shows you how to create a mobile solution using Servoy and phonegap.

Getting started
-------------
You can download the svyMobile project through git and import into the Servoy Developer to view the solution.

Building Phonegap solution
-------------
### Phonegap CLI requirements
[Node.js](nodejs.org) - Javascript runtime. (v6.1 is used in this solution)

[GIT](git-scm.com) - Open source dist system. (v1.9 is used in this solution)

[Phonegap CLI](http://docs.phonegap.com/references/phonegap-cli/install/) (v6.5 is used in this solution)

### Platform specific software requirements
[Android SDK](https://developer.android.com/studio/index.html) - For devices running Android.

[Xcode](https://developer.apple.com/download) - For iOS devices.

*Note that you can only build for iOS on a machine running Mac OS.

Build commands
-------------

### Install grunt and some additional plugins (Optional)
Grunt is a javascript task runner that will help automate some of the building processes. 
All configurations for this tool will be in the Gruntfile.js
```
npm install 
```
### Android specific commands
```
//run android emulator (default name is 'EMU')
grunt buildAE

//build a debug binary and send it to the running emulator
grunt buildDD



