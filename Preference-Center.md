## Enable Preference Center

To enable the preference center functionality, follow these steps:
1. Add `.enablePreferenceCenter("preferenceCenterCredentialsString")` to the config builder in `Optimove.initialize()`
2. You can find the preference center credentials string in your Optimove preference center settings screen.

```swift
Optimove.initialize(this, new OptimoveConfig.Builder(
            "optimoveCredentials",
            "optimobileCredentials")
            .enablePreferenceCenter("preferenceCenterCredentials")
            .build());
```
**Important:** You'll also need to provide your Optimove credentials for the preference center feature to work.


#### Delayed Initialization 

You can call `Optimove.setCredentials()` with an extra `preferenceCenterCredentials` argument of type `String?`

1. Retrieve the `preferenceCenterCredentials` string from your Optimove preference center settings screen.
2. Pass this string along with your other credentials in the `Optimove.setCredentials()` method as shown below:

```swift
   Optimove.setCredentials(
                        optimoveCredentials: yourOptimoveCredentials,
                        optimobileCredentials: yourOptimobileCredentials,
                        preferenceCenterCredentials: yourPreferenceCenterCredentials
                    )
```

## Retrieving a List of Preferences

To fetch a list of customer preferences, use the `getPreferencesAsync` method. Here’s an example implementation: 
```swift
private func getPreferences() {
    do {
        try OptimovePreferenceCenter.getInstance().getPreferencesAsync { result, preferences in
            DispatchQueue.main.async {
                switch result {
                case .success:
                    self.preferences = preferences
                    self.errorMessage = nil
                case .errorUserNotSet:
                    self.errorMessage = "User not set."
                case .error:
                    self.errorMessage = "Failed to fetch preferences."
                }
            }
        }
    } catch {
        self.errorMessage = error.localizedDescription
    }
}
```

## Set customer preferences
For updating customer preferences use `setCustomerPreferencesAsync`: 

```swift
private func updatePreferences() {
    var updates: [PreferenceUpdateRequest] = preferences?.topics.map { topic in
        PreferenceUpdateRequest(topicId: topic.id, subscribedChannels: [.sms])
    } ?? []

    do {
        try OptimovePreferenceCenter.getInstance().setPreferencesAsync(updates: updates) { result in
            switch result {
            case .success:
                self.errorMessage = nil
                getPreferences()
            case .errorUserNotSet:
                self.errorMessage = "User not set."
            case .error:
                self.errorMessage = "Failed to update preferences."
            }
        }
    } catch {
        self.errorMessage = error.localizedDescription
    }
}
```
