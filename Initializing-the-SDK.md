# Preface

Optimove SDK provides frameworks:

| Framework | Mach-O type | Allow app extension API only |
| --- | --- | --- |
| OptimoveSDK | static | disabled |
| OptimoveNotificationServiceExtension | dynamic | enabled |
| OptimoveCore | dynamic | enabled |

## 1. Installation the Optimove SDK

[Cocoapods](Installation-via-Cocoapods)

[Carthage](Installation-via-Carthage)

## 2. Adding Optimove SDK Details

You will receive from Optimove Product Integration team the following details to add to your SDK initialization:

- ***YOUR_OPTIMOVE_TENANT_TOKEN*** – Your unique SDK token in order to identify you from other SDKs
- ***YOUR_OPTIMOVE_CONFIG_NAME*** – The mobile config used to store your app events

Call the SDK's initialization function from your `AppDelegate`'s `application(_:didFinishLaunchingWithOptions:)` callback. Then make sure to register for remote notifications (mandatory step) by calling `UIApplication.shared.registerForRemoteNotifications()`. See code example below:

```swift
class AppDelegate: UIResponder, UIApplicationDelegate {

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
        // Initialize the Optimove SDK
        let info = OptimoveTenantInfo(tenantToken: "<YOUR_TENANT_TOKEN>", configName:"<YOUR_CONFIG_NAME>")
        Optimove.configure(for: info)

        // Register Remote Notification Registration - a must
        UIApplication.shared.registerForRemoteNotifications()
    }

}
```

> Make sure that you’re calling the following code EVERY time the app runs. Apps need to re-register with APNs as device tokens can change arbitrarily .

```swift
UIApplication.shared.registerForRemoteNotifications()
```

## 3. Optional: Direct Firebase SDK dependency

If you already using the Firebase SDK, you must initialize your `FirebaseApp` before initializing our SDK by calling `FirebaseApp.configure()` before `Optimove.configure(for:)`
Note: Failing to add this function when you are already using your own Firebase SDK will cause unexpected behavior, as well as crashes.

See code snippet example below:

```swift
class AppDelegate: UIResponder, UIApplicationDelegate {

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
        //Add this "before" Optimove.configure(for: info) - a must
        FirebaseApp.configure()

        // Initialize the Optimove SDK
        let info = OptimoveTenantInfo(tenantToken: "<YOUR_TENANT_TOKEN>",configName:"<YOUR_CONFIG_NAME>")
        Optimove.configure(for: info)

        // Mandatory Remote Notification Registration
        UIApplication.shared.registerForRemoteNotifications()
    }

}
```

## 4. AppDelegate Callbacks Forwarding

In order to forward the AppDelegate Callbacks, inside your `AppDelegate` class, locate/implement the following callbacks accordingly:

See code snippet example below:

```swift
func application(_ application: UIApplication,
                    didReceiveRemoteNotification userInfo: [AnyHashable: Any],
                    fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
    let isHandledByOptimove = Optimove.shared.didReceiveRemoteNotification(userInfo: userInfo, didComplete: completionHandler)
    if isHandledByOptimove { return }
    // The remote notification didn't originate from Optimove's servers, so the app must handle it. Below is the default implementation
    completionHandler(.noData)
}

func application(_ application: UIApplication,
                    didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
    Optimove.shared.application(didRegisterForRemoteNotificationsWithDeviceToken: deviceToken)
}
```

> Make sure that you’re calling the following code EVERY time the app runs. Apps need to re-register with APNs as device tokens can change arbitrarily .

```swift
UIApplication.shared.registerForRemoteNotifications()
```

## 5. Setting up Capabilities

To setup Capabilities, open the **Capabilities** page for your Application's App Target as follows:

1. Enable the `Push Notifications` capability
2. Enable the `Remote Notifications` capability within `Background Modes`
3. Enable the `App Groups` capability and add the following group: `group.<YOUR_APP_BUNDLE_ID>.optimove`

![Capabilities](images/capabilities.png)
