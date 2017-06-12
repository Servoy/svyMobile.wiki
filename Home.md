Welcome to the svyMobile wiki!

This wiki provides comprehensive documentation for using the **svyMobile ** sample, which shows you how to create a mobile solution using Servoy and phonegap.

Getting started
-------------
You can import the svyMobile project through the Servoy Developer to view the solution.

Building Phonegap solution
-------------
In order to build the phonegap portion of this sample you will need some additional software:
Some requirements that are needed by the CLI version.
Node.js (nodejs.org) - Javascript runtime. 
Git (git-scm.com) - Open source dist system. 
NPM (package manager) comes with Node.js.

Versions used
Node.js v6.11, Git v1.9, NPM v3.1, Phonegap v6.5

Install phonegap using the command with administrative control:
$ npm install -g phonegap

Create a new phonegap project
$ phonegap create /app/path --id “my.app.id” --name “my app”

You will need to download some additional software - In particular Node.JS, NPM, Phonegap CLI, git, Android SDK or XCode.  

Once you have those packages installed you can start building the app using the following commands:
```
//first install all required packages
npm install 

//variables such as exported War dir and solution name can be modifed in the Gruntfile.js (globalVars)

//Startup Servoy Developer and import and activate the 'svyMobile' solution.
 
//Run the Android emulator
grunt runAndroidEmu 

//Builds the phonegap solution and sends the binary to the emulator.  
//This command will launch the application and allow you to view the solution in an emulator. 
//It connects to the Servoy developer's running build. (assuming it uses the default port 8080)
grunt buildForAndroidEmu

//When you are ready to build a production ready version of the app.
grunt buildForAndroid
