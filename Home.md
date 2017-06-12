Welcome to the svyMobile wiki!

This wiki provides comprehensive documentation for using the **svyMobile ** sample, which shows you how to create a mobile solution using Servoy and phonegap.

Getting started
-------------
You can download the svyMobile project through git and import into the Servoy Developer to view the solution.

Building Phonegap solution
-------------
Some requirements that are needed by the Phonegap CLI.
Node.js (nodejs.org) - Javascript runtime. 
Git (git-scm.com) - Open source dist system. 
NPM (package manager) comes with Node.js.

Versions used in this wiki:

Node.js v6.11, Git v1.9, NPM v3.1, Phonegap v6.5

Once you have those packages installed you can start building the app using the following commands:
```
//first install all required packages
npm install 

//Startup Servoy Developer and import and activate the 'svyMobile' solution.
 
//Run the Android emulator
grunt buildAE

//Builds a debug binary and will send it to the running emulator
//It connects to the Servoy developer's running build. (assuming it uses the default port 8080)
grunt buildDD

