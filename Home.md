Welcome to the svyMobile wiki!

This wiki provides comprehensive documentation for using the **svyMobile** sample, which shows you how to create a mobile solution using Servoy and phonegap.

Getting started
-------------
You can download the svyMobile project through git and import into the Servoy Developer to view the solution.

Creating Binary for iOS/Android Devices
----------------------------------------
In order to build the binary correctly with all features we need to first register for push notification accounts at [FCM](https://firebase.google.com/docs/cloud-messaging/).  Make sure to download the two files (google-services.json,GoogleService-Info.plist) from FCM console after registration.

Use Servoy's [Cloud Control Center](https://admin.servoy-cloud.eu/). The service will help you fill out the configurations required and generate a native mobile binary.

![image](https://github.com/Servoy/svyMobile/assets/7150474/94e9c8b2-0996-4a9c-a484-f466521c812a)
![image](https://github.com/Servoy/svyMobile/assets/7150474/38314034-1886-4e95-9a71-7f1aee620aa6)
![image](https://github.com/Servoy/svyMobile/assets/7150474/6b3a354c-8bf6-40ac-ba37-26b2bc2df7cd)
![image](https://github.com/Servoy/svyMobile/assets/7150474/978a4de7-11d6-4657-998f-cd1a65535742)
![image](https://github.com/Servoy/svyMobile/assets/7150474/22cd3cfe-f61c-4389-9287-094771adacd2)

## 


For more deployment details check out the following [guide](https://docs.google.com/document/u/1/d/e/2PACX-1vTVw6Q4RYwnZE9F4f_-kRxxhFX-yV0adL_wdHwADJMNLGwBa9fUQaEF2LWuW3xD_kW3sOowrQZEXbvY/pub?&embedded=true).



PWA
-------------
The application can also be installed as a PWA from mobile/desktop browsers.

To setup your own manifest.json and head-index-contributions.html file. Use either the template from within the media folder of svyMobile Solution or if starting from a new solution, right click on the media and generate the files.

You can also get an example with some custom icon sizes via a thirdparty [web application](https://app-manifest.firebaseapp.com/).  Make sure to update the images referenced in the zip provided when importing to the media node of your solution.

For more information please follow the wiki [here](https://wiki.servoy.com/pages/viewpage.action?pageId=22413412)

If you want to setup service-workers, add a loader script by using plugins.ngclientutils.contributedTags.
Keep the actual service-worker.js within the root context.  If running developer the ROOT context can be found under the installation directory (application_server/server/webapps/ROOT)




