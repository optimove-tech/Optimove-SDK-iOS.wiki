## Preface

Optimove SDK provides frameworks:

| Framework                            | Mach-O type | Allow app extension API only |
| ------------------------------------ | ----------- | ---------------------------- |
| OptimoveSDK                          | dynamic     | disabled                     |
| OptimoveNotificationServiceExtension | dynamic     | enabled                      |
| OptimoveCore                         | dynamic     | enabled                      |

> Since version 3.0.0, the OptimoveSDK framework became a `dynamic` framework, before it was a `static` framework.

## Installation of the Optimove SDK

[Cocoapods](Installation-via-Cocoapods)

[Carthage](Installation-via-Carthage)

[SwiftPM](Installation-via-SPM)

## Adding Optimove SDK Details

Depending on which features were enabled for your app you will be able to retreive the following credentials from your Mobile Marketing UI.

- **YOUR_OPTIMOVE_CREDENTIALS** – Your unique SDK token in order to identify your Optimove tenant
- **YOUR_OPTIMOVE_MOBILE_CREDENTIALS** – The mobile config used to identify your app bundle

The SDK can be initialized with either credential depending on which features are to be used, or both. But at least one must be provided to initialize.

Call the SDK's initialization function from your `AppDelegate`'s `application(_:didFinishLaunchingWithOptions:)` callback.

```swift
class AppDelegate: UIResponder, UIApplicationDelegate {
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
        let config = OptimoveConfigBuilder(optimoveCredentials: "<YOUR_OPTIMOVE_CREDENTIALS>", optimobileCredentials: "<YOUR_OPTIMOVE_MOBILE_CREDENTIALS>")
            .build()

        Optimove.initialize(with: config)
    }
}
```

## Delaying SDK configuration

If you want to delay the SDK configuration, you can do so by calling the `OptimoveConfigBuilder(region: Region, features: [Feature])` method with a region and features set that provides by Optimove CMS specialist. You can then call the `Optimove.setCredentials(optimoveCredentials: String?, optimobileCredentials: String?)` method to configure the SDK with the provided credentials.

Example:

```swift
let config = OptimoveConfigBuilder(region: .US, features: [.optimove, .optimobile]).build()
Optimove.initialize(with: config)

// time passes...

Optimove.setCredentials(optimoveCredentials: "OPTIMOVE_TOKEN", optimobileCredentials: "OPTIMOBILE_TOKEN")
```

## Setting up Capabilities

**IMPORTANT**
If you are upgrading Optimove iOS SDK from a version older than 3.3.0, you have to follow [SDK setup capabilities](SDK-Setup-Capabilities) to complete a migration from an AppGroup storage object to the shared defaults object.
Otherwise, you can skip this section if you're installing or upgrading the Optimove iOS SDK version equal to or higher than 3.3.0.
