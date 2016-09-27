Rover **requires** the use of the [Google Proximity API](https://developers.google.com/beacons/proximity/guides) to detect beacons on Android. This guide will walk you through the process of registering your beacons with Google so Android devices can detect them in the most stable and battery-efficient way possible. 

This guide assumes you have already added beacons to your Rover Proximity App. If you haven't yet, you can learn more on our [getting started guide](https://www.rover.io/getting-started/)

# Creating a Google Project

In order for Rover to register your beacons you must have a Google project to register them to.

1. Go to the [Google Developers Console](https://console.developers.google.com).
2. Click Create Project
![](https://www.rover.io/assets/img/wiki/createproject.png)
3. Name your project.
![](https://www.rover.io/assets/img/wiki/createproject2.jpg)
4. Click create, and wait for the confirmation that the new project has been made.

# Register the beacons with Rover

1. In the [Rover Settings app](https://app.rover.io/settings/) click on Google Proximity API.
![](https://www.rover.io/assets/img/wiki/proximity-api-rover.jpg)
2. If you are logged into multiple Google accounts, please choose the account which has the project you wish to register the beacons to.
![](https://www.rover.io/assets/img/wiki/selectaccount.jpg)
3. Give Rover the permissions to view your Google Cloud Projects, and view and modify your beacons
![](https://www.rover.io/assets/img/wiki/googlepermissions.jpg)
4. You are now on the final step. Select the correct Google Project from the dropdown that you wish to register your beacons to.**IMPORTANT:** Currently, you can register beacons to a Google Project ONE time only! Thus it is important that you register these beacons to the correct project. We strongly advise against registering beacons to a 'Test' project, unless you do not want to use them in your final beacon deployment.
![](https://www.rover.io/assets/img/wiki/confirmproject.jpg)
5. If you have confirmed this is the correct project, click 'Select Project'.  If done correctly, you will receive a confirmation message indicating how many beacons were registered.
![](https://www.rover.io/assets/img/wiki/success.jpg)
6. To double check, open the [Rover Proximity app](https://app.rover.io/proximity/) You should now see checkmarks if the beacon has been successfully registered with Google.
![](https://www.rover.io/assets/img/wiki/proximity-google.jpg)

You have now successfully registered your beacons with Google. If you ever add new beacons into your proximity app, please revisit the integration page and click 'Resync'

# Adding the Google Nearby API to your app

The final step you must complete is setting up the Google Nearby API in your app so it can detect beacons. Google provides a [comprehensive guide here](https://developers.google.com/nearby/messages/android/get-started)

**Important:** 
When getting your Nearby API key as outlined in the walkthrough above, you must select the same project you registered the beacons to in the first part of this guide. Otherwise your app will not be monitoring for the correct beacons.