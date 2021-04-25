# Preface

Optimove SDK provides frameworks:

| Framework | Mach-O type | Allow app extension API only |
| --- | --- | --- |
| OptimoveSDK | dynamic | disabled |
| OptimoveNotificationServiceExtension | dynamic | enabled |
| OptimoveCore | dynamic | enabled |

> Since version 3.0.0, the OptimoveSDK framework becomes a `dynamic` framework before it was a `static` framework.

## 1. Installation of the Optimove SDK

[Cocoapods](Installation-via-Cocoapods)

[Carthage](Installation-via-Carthage)

[SwiftPM](Installation-via-SPM)

## 2. Adding Optimove SDK Details

You will receive from the Optimove Product Integration team the following details to add to your SDK initialization:

- ***YOUR_OPTIMOVE_TENANT_TOKEN*** – Your unique SDK token to identify you from other SDKs
- ***YOUR_OPTIMOVE_CONFIG_NAME*** – The mobile config used to store your app events

Call the SDK's initialization function from your `AppDelegate`'s `application(_:didFinishLaunchingWithOptions:)` callback. Then make sure to register for remote notifications (mandatory step) by calling `UIApplication.shared.registerForRemoteNotifications()`. See code example below:

```swift
class AppDelegate: UIResponder, UIApplicationDelegate {

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
        let tenant = OptimoveTenantInfo(tenantToken: "<YOUR_TENANT_TOKEN>", configName:"<YOUR_CONFIG_NAME>")
        Optimove.configure(for: tenant)
    }

}
```

## 3. AppDelegate Callbacks Forwarding

To forward the AppDelegate Callbacks inside your `AppDelegate` class, locate/implement the following callbacks accordingly:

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

## 4. Setting up Capabilities

**IMPORTANT**
If you are upgrading Optimove iOS SDK from a version older than 3.3.0, you have to follow [SDK setup capabilities](SDK-Setup-Capabilities) to complete a migration from an AppGroup storage object to the shared defaults object.  
Otherwise, you can skip this section if you're installing or upgrading the Optimove iOS SDK version equal to or higher than 3.3.0.
