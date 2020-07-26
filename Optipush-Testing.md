You can send test push notifications to your apps without needing them to be deployed on an app marketplace.

**Requirements:**
* Your test app needs to be configured in Optimove
* The customer ID must be available in the Optimove database in order to identify the test devices
* The setUserId function must be called to identify the user for that device
* Sending a test push notification will send a push notification to all devices the user associated with the particular customer ID is signed into
* This can be done under both configVersions - staging & production