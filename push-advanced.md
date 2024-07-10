## Supporting Pictures and Action Buttons in Notifications

When sending a push notification you can attach a picture or action buttons to it. They will show on iOS 10+ devices.

The notification will expand upon swiping the notification on devices supporting 3D Touch. In order to enable this functionality you need to add a Notification Service Extension to your application.

In order to enable Optimove to track the push notifications, you'll need to add a `Notification Service Extension` to your project for each App-target. This app extension creates a process that handles incoming Push Notifications manipulation. To add this extension to your app please follow the steps below:

1. Select `File > New > Target` on XCode
2. Select the Notification Service Extension target from the `iOS > Application` section
![Adding Notification Extension Service template](images/add-nse.png)
3. Click `Next`
4. Specify a name for your extension
5. Click `Finish`
6. In your `Podfile` add a new target matching the extension's name
7. Locate the `Notification Service Extension`'s `target` declaration
8. Add the `OptimoveNotificationServiceExtension` SDK to the target's dependencies list

If using CocoaPods, add the following to your Podfile and run `pod install`.

**`Podfile` code snippet**

```ruby
# The Optimove SDK supports iOS version 10 and higher
platform :ios, '10.0'

target 'My Application' do # Your app target
  use_frameworks!
  pod 'OptimoveSDK', '~> 5.0' # We've added this dependency in a previous step
end

target 'My Notification Extension' do # Your new extension target
  use_frameworks!
  pod 'OptimoveNotificationServiceExtension', '~> 5.0'
end
```

Then replace the contents of `NotificationService.swift` with the following lines:

```swift
import UserNotifications
import OptimoveNotificationServiceExtension

class NotificationService: UNNotificationServiceExtension {
    override func didReceive(_ request: UNNotificationRequest, withContentHandler contentHandler: @escaping (UNNotificationContent) -> Void) {
        OptimoveNotificationService.didReceive(request, withContentHandler: contentHandler)
    }
}
```

Optimove's helper function automatically adds picture attachments and buttons to the notification content. You can modify the content before calling `didReceive` or replace the implementation with your own.

## Supporting push delivery tracking, dismissed tracking and badges

For push delivery tracking, dismissed tracking and badges to work correctly you need to

1. Set up a Notification Service Extension as described above
2. Add the `App Groups` capability to your App and Notification Service Extension targets
3. Set group to `group.{your.app.target.bundle.identifier}.optimove` for both targets

> Note that due to iOS limitations badge is not set when app is in the foreground

## Handling notification action buttons

When a user interacts with your push message the `pushOpenedHandlerBlock` will be called, in this block you can provide further behavior to handle custom actions.

```swift
let cfg = OptimoveConfigBuilder(optimoveCredentials: "<YOUR_OPTIMOVE_CREDENTIALS>", optimobileCredentials: "<YOUR_OPTIMOVE_MOBILE_CREDENTIALS>")
    .setPushOpenedHandler(pushOpenedHandlerBlock: { (notification : PushNotification) -> Void in
        //- Inspect notification data and do work.
        if let action = notification.actionIdentifier {
            print("User pressed an action button.")
            print(action)
            print(notification.data)
        } else {
            print("Just an open event.")
        }
    })
    .build()

Optimove.initialize(config: cfg)
```

## Handling Background Data Pushes

When you send a background data push with Optimove, the `content-available` flag will be set on the notification.

This will allow your app to be woken up to process the push notification in the background.

> Make sure you have enabled the "Remote notifications" background mode in your project's "Capabilities" settings

The background push notification will trigger the `application:didReceiveRemoteNotification:fetchCompletionHandler:` application delegate:

```swift
// iOS9 handler for push notifications
// iOS9+10 handler for background data pushes (content-available)
func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable: Any], fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
        // userInfo["aps"]["content-available"] will be set to 1
        // userInfo["custom"]["a"] will contain any additional data sent with the push

        completionHandler(UIBackgroundFetchResult.noData)
    }
```

Note if you set a title & message then a notification will be shown to the user. If you want the push to be silent, don't set a title or message when sending.

## Troubleshooting

#### Notification pictures are not showing

Make sure you have added NotificationServiceExtension and set up app groups as described above.

#### No open metrics

If you are setting `UNUserNotificationCenter.current().delegate`, you may be overriding the one from Optimove. You can

- verify this is the case by not setting your delegate temporarily
- check if functionality you are after is achievable with optimove handlers (e.g. `setPushOpenedHandler`, `setPushReceivedInForegroundHandler`)
- if not, append desired logic instead of overriding it. For example, you can either call our delegate from your delegate or copy relevant bits doing open tracking