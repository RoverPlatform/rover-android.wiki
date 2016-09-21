Rover uses [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging/) (FCM) to deliver notifications on Android. FCM is the next [iteration and replacement](https://developers.google.com/cloud-messaging/faq) for GCM (Google Cloud Messaging). 

# Get your Server Key from Google

In order to configure your Rover application for FCM, you must first obtain a Server Key from Google.

1. Go to the [Firebase Console](https://console.firebase.google.com).
2. Select an existing project. Or click Create New Project, enter a project name and click Create:
![](https://images-rover-io.imgix.net/wiki/fcm-1.jpg)
3. Click on the gear icon beside your project name, then select Project settings.
![](https://images-rover-io.imgix.net/wiki/fcm-2.jpg)
4. Click on the Cloud Messaging tab, then copy your Server Key. 
![](https://images-rover-io.imgix.net/wiki/fcm-3.jpg)

# Configure Rover to use FCM

1. In the [Rover Settings app](https://app.rover.io/settings/) click on Android.
![](https://images-rover-io.imgix.net/wiki/fcm-4.jpg)
2. Click on the plus sign to bring up the FCM form.
![](https://images-rover-io.imgix.net/wiki/fcm-5.jpg)
3. Paste the Server Key you copied from Firebase and hit Save.
![](https://images-rover-io.imgix.net/wiki/fcm-6.jpg)
4. If were are already using FCM in your Android application you are done. If not however, you must also integrate FCM into your Android application. To do this, return to the FCM console and select the project you previously created. Click to add an app.
![](https://www.rover.io/wiki/fcm6.jpg)
5. Select 'Android' as the platform and then follow the steps Google provides for completing the integration
![](https://www.rover.io/wiki/fcm5.jpg)