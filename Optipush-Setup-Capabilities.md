# Optipush: Setting up Capabilities

Open the **Capabilities** section of your Notification Service Extension's Target and follow the steps below:

1. Enable the `App Groups` capability and add the following group: `group.<YOUR_APP_TARGET_BUNDLE_ID>.optimove`
![App groups](images/app-group.png)

> ***App Groups*** allow the `Notification Service Extension` and the Application processes to communicate, even though they run in different, isolated environments.
