Welcome to the svyMobile wiki!

This wiki provides comprehensive documentation for using the **svyMobile** sample, which shows you how to create a mobile solution using Servoy and phonegap.

Getting started
-------------
You can download the svyMobile project through git and import into the Servoy Developer to view the solution.

For additional documentation in regards to deployment to the App Stores via Phonegap Cloud check out the following [guide](https://docs.google.com/document/u/1/d/e/2PACX-1vTVw6Q4RYwnZE9F4f_-kRxxhFX-yV0adL_wdHwADJMNLGwBa9fUQaEF2LWuW3xD_kW3sOowrQZEXbvY/pub).

Requirements
-------------
### Phonegap CLI requirements
[Node.js](https://nodejs.org) - Javascript runtime. (v6.1 is used in this solution)

[GIT](https://git-scm.com) - Open source dist system. (v1.9 is used in this solution)

[Phonegap CLI](http://docs.phonegap.com/references/phonegap-cli/install/) (v6.5 is used in this solution)

### Platform specific requirements
[Android SDK](https://developer.android.com/studio/index.html) - For devices running Android.

[Xcode](https://developer.apple.com/download) - For iOS devices.

*Note that you can only build for iOS on a machine running Mac OS.

### Phonegap Build
Alternatively you can use the [PhoneGap Build Service](https://build.phonegap.com) instead of building through CLI. If you are going this route you would only need to provide a zip archive with the structure of the app folder.  (config.xml && www folder).

## Plugin Usage
Note that the current build uses a few cordova plugins which require additional account registration. [FCM](https://firebase.google.com/docs/cloud-messaging/) in particular requires an additional file to build properly (google-services.json).  Please refer to the particular plugins documentation on this matter.

# Installation and Configration
Install phonegap using the command with administrative control:
```
npm install -g phonegap
```

Create a new phonegap project (Optional* Note that the repository already has an 'app' directory generated)
```
phonegap create /app/path --id “my.app.id” --name “my app”
```

### Phonegap directory structure

Important items and directories that will be auto generated.

config.xml --> main configuration file

platforms -- > platform source (auto generated) *

plugins -- > native plugins (camera, location, etc..) *

www -- > application source

*Empty until you generate a build or install plugins.

You can see the structures generated for this particular sample [here](https://github.com/Servoy/svyMobile/tree/master/app).

--------------
In order to connect to a servoy app - we use an iframe in the main index.html file.
```
<iframe id="iframe" src='http://10.0.2.2:8080*/solutions/*solutionName/index.html?f=main' 
style="width:100vw; height:100vh; border: none;">
</iframe>
```
The full index.html example can be found [here](https://github.com/Servoy/svyMobile/blob/master/app/www/index.html).

*If using the android emulator we can specify the 10.0.2.2 address. This will point to localhost/127.0.0.1.  When deploying a production release the src attribute must be updated to point to the deployed app URL.

# Generate a Phonegap build

### Build for Android
```
phonegap build android --debug or --release
```
### Build for iOS
```
phonegap build ios --debug or --release
```
Running either of the commands will generate a ios/android folder within the ‘platforms’ directory.

It will also output the build files under :
myapp/platforms/android/build/
myapp/platforms/ios/build/ 

### Run in Android emulator
```
phonegap run android
```
### Build for iOS
```
phonegap run ios
```

## Install grunt (Optional)
Grunt is a javascript task runner that can help automate some of the building processes. 
All configurations for this tool will be in the 'Gruntfile.js' file.  

install grunt and it's plugins.
```
npm install -g grunt-cli
npm install 
```

# Grunt commands
update build versions
```
grunt bump
```
setup Phonegap app project
```
grunt setupApp
```
deploy a build using scp
```
grunt deploy
```
### Android

run android emulator
```
grunt buildAE
```
build a debug binary and send it to the running emulator
```
grunt buildDD
```
build a release binary
```
grunt buildDR
```

### iOS
Build a debug binary and startup an emulator
```
grunt buildID
```

Build a release binary.
```
grunt buildIR
```

## Deploying to App store (Android)
### Generate a key store
```
$ keytool -genkey -v -keystore my-release-key.keystore -alias alias_name -keyalg RSA -keysize 2048 -validity 10000
```

### Create a build.json file
```
{
    "android": {
           "release": {
           "keystore": "my-release-key.keystore",
            "storePassword": "***",
            "alias": "Android key",
            "password" : "***",
            "keystoreType": ""
        }
    }
}
```
### Build a signed binary using the keystore
```
phonegap build android --release --buildConfig build.json
```

## Deploying to App store (iOS)

### Sign up for Apple Developer account
1. Create Certificates for iOS Distribution
2. Add iOS application ID “my.app.id” (same ID as in the config.xml file.
3. Add iOS Provision Profiles for your application
4. Use Xcode to generate a build.













