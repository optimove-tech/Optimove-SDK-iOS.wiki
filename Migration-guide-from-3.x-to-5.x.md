## Migration

This guide will help you migrate to a new major version of the Optimove SDK. v5 contains all features present in v3 and adds in-app messaging, deferred deep linking, extended device support and more.

### Prerequisites

In order to start using Optimove SDK v5 you must provide credentials which can be retreived from your Mobile Marketing UI. To gain access to this, please make a request to the Optimove Product Integration team.

> **Important Note**: Optimove Mobile integration can begin as soon as you have received access to the Mobile Marketing UI, however tracking custom events and Track and Trigger functions require configuration with the Optimove Product Integration team.

### Updating dependency

Carthage: Run `carthage update`.

Cocoapods: Run `pod update`

SPM: Select the package in Xcode under Package Dependencies, right click and select Update Package

### Initialization

Update SDK initialization to the following.

```swift
//v3
let tenant = OptimoveTenantInfo(tenantToken: "<YOUR_TENANT_TOKEN>",
configName:"<YOUR_CONFIG_NAME>")

Optimove.configure(for: tenant)

//v5
let config = OptimoveConfigBuilder(
    optimoveCredentials: "your-optimove-credentials",
    optimobileCredentials: "your-optimobile-credentials"
).build()

Optimove.initialize(with: config)
```

- For track and trigger integrations only Optimove credentials are required.
- For mobile push and all other features both sets of credentials will be required before moving to production, however mobile feature integration can be tested with only the Optimobile credentials.

### Mobile Push

To migrate mobile push to v5 please perform the following steps

- Remove your UNNotificationCenterDelegate, these methods are automatically swizzled by the SDK.

- In your Notification Service extension project, replace the contents of `NotificationService.swift` with the following lines:

```swift
import UserNotifications
import OptimoveNotificationServiceExtension

class NotificationService: UNNotificationServiceExtension {
    override func didReceive(_ request: UNNotificationRequest, withContentHandler contentHandler: @escaping (UNNotificationContent) -> Void) {
        OptimoveNotificationService.didReceive(request, withContentHandler: contentHandler)
    }
}
```
- When you want to register the device for push and prompt the user call `Optimove.shared.pushRequestDeviceToken()`

- Follow the [setup](push-setup) steps to upload your gateway credentials to the Mobile Marketing UI.

- To get the most of the push features [review the advanced features](push-advanced)