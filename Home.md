Welcome to the svyMobile wiki!

This wiki provides comprehensive documentation for using the **svyMobile** sample, which shows you how to create a mobile solution using Servoy and phonegap.

Getting started
-------------
You can download the svyMobile project through git and import into the Servoy Developer to view the solution.

In order to build the binary correctly, one needs to register for push notification accounts first.  Then utilize the following app [template.zip](https://drive.google.com/open?id=1h7KdGeIFq-ELwM3eFeY-cplIrLrI6rtk).
Within the template we must also replace the two files (google-services.json,GoogleService-Info.plist).  Then use the following guide to build the app via phonegap cloud build service.  

For more deployment details check out the following [guide](https://docs.google.com/document/u/1/d/e/2PACX-1vTVw6Q4RYwnZE9F4f_-kRxxhFX-yV0adL_wdHwADJMNLGwBa9fUQaEF2LWuW3xD_kW3sOowrQZEXbvY/pub?&embedded=true).

## Plugin Usage
Note that the current build uses a few cordova plugins which require additional account registration. [FCM](https://firebase.google.com/docs/cloud-messaging/) in particular supports the push messaging feature, will require additional files to build properly (google-services.json,GoogleService-Info.plist).  Please refer to the particular plugins documentation on this matter.












