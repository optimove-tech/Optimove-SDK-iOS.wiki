# Optipush: Handling Dynamic Deep Links from Optimove

When an Optipush notification is sent with a deep link, it can be passed to the hosting application using the `OptimoveDeepLinkCallback`.

1. The `UIViewController` class that is responsible for deep link routing needs to conform to the `OptimoveDeepLinkCallback` protocol by doing the following:
   1. Implement the `didReceive(deepLink:)` callback
   2. Get the targeted screen from the `OptimoveDeepLinkComponents`'s `screenName` property
   3. Get any custom, personalized parameters from the `OptimoveDeepLinkComponents`'s `params` property
2. Register the `OptimoveDeepLinkCallback` to receive Deep Links from the SDK if available: `Optimove.shared.register(deepLinkResponder: OptimoveDeepLinkResponder(self))`

Example code snippet:

```swift
class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        Optimove.shared.register(deepLinkResponder: OptimoveDeepLinkResponder(self))
    }
}

extension ViewController: OptimoveDeepLinkCallback {

    func didReceive(deepLink: OptimoveDeepLinkComponents?) {
        guard let deepLink = deepLink else {
            // Here you could handle an error
            return
        }

        // Retrieve the targeted screen name
        let screenName = deepLink.screenName

        // Retrieve the deep link Key-Value parameters
        let deepLinkParams = deepLink.parameters
    }
}
```
