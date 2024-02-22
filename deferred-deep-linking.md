Deep linking allows users to reach app content by clicking a link. This can be achieved even if the app is not installed.

## Setup in Optimove

Go to settings and select 'Configuration' under the 'Deferred Deep Linking' heading to start.

Click 'Edit Configurations'

Enter the subdomain (of the lnk.click domain) that you want to use for your Deferred Deep Links. This _must_ match the domain you set in the Associated Domains capability in your Xcode project.

Toggle the switch next to iOS Config on. Enter the URL to your app in the App Store, the Bundle ID for your app and your Apple Developer Account Team ID (which can be found in the [Apple Membership Section](https://developer.apple.com/account/#/membership)).

## Project setup

To integrate deep linking into your Swift project, you have to complete the following steps.

If your app doesn't use scenes, add to your `AppDelegate.swift`:

```swift
func application(_ application: UIApplication, continue userActivity: NSUserActivity, restorationHandler: @escaping ([UIUserActivityRestoring]?) -> Void) -> Bool {
    return Optimove.shared.application(application, continue: userActivity, restorationHandler: restorationHandler)
}
```

If your app uses scenes: add to `SceneDelegate.swift`:

```swift
func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
    guard let _ = (scene as? UIWindowScene) else { return }

    // Deep links from cold starts
    if let userActivity = connectionOptions.userActivities.first {
        Optimove.shared.scene(scene, continue: userActivity)
    }
}

func scene(_ scene: UIScene, continue userActivity: NSUserActivity) {
    Optimove.shared.scene(scene, continue: userActivity)
}
```

Configure a deep link handler:

```swift
let cfg = OptimoveConfigBuilder(optimoveCredentials: "<YOUR_OPTIMOVE_CREDENTIALS>", optimobileCredentials: "<YOUR_OPTIMOVE_MOBILE_CREDENTIALS>")
    .enableDeepLinking({ (resolution) in
        print("Deep link resolution result: \(resolution)")
    })
    .build()
Optimove.initialize(config: cfg)
```

Finally, you need to associate a domain with your app. Note that the subdomain you specify here should match the one you specified on the deep link configuration page in the Mobile Marketing UI.

1. Add the Associated Domains capability to your main app target
2. Set 'domains' to `applinks:{yourSubdomain}.lnk.click`