Welcome to the svyMobile wiki!

This wiki provides comprehensive documentation for using the **svyMobile ** sample, which shows you how to create a mobile solution using Servoy and phonegap.

Getting started
-------------
You can download the svyMobile project through git and import into the Servoy Developer to view the solution.

Building Phonegap solution
-------------
### Phonegap CLI requirements
[Node.js](nodejs.org) - Javascript runtime. (v6.1 is used in this wiki)

[GIT](git-scm.com) - Open source dist system. (v1.9 is used in this wiki)

[Phonegap CLI](http://docs.phonegap.com/references/phonegap-cli/install/) (v6.5 is used in this wiki)

### Platform specific software requirements
[Android SDK](https://developer.android.com/studio/index.html) - For devices running Android.

[Xcode](https://developer.apple.com/download) - For iOS devices.

*Note that you can only build for iOS on a machine running Mac OS.

Build commands
-------------
Once you have installed the required software above, you can start building using the following commands:

//first install all required packages using NPM.
npm install 

//Next startup the Servoy Developer and import/activate the 'svyMobile' solution.
 
//Use the javascript task runner 'grunt' to build a binary and execute commands.  This tool will help automate some of the Phonegap commands.

//Run the Android emulator (default name is 'EMU' - this should be changed to whatever your emulator name is.)
grunt buildAE

//Builds a debug binary and will send it to the running emulator
//It connects to the Servoy developer's running build. (assuming it uses the default port 8080)
grunt buildDD

