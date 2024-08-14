## Enable Preference Center

To enable the preference center functionality, follow these steps:
1. Add `.enablePreferenceCenter("preferenceCenterCredentialsString")` to the config builder in `Optimove.initialize()`
2. You can find the preference center credentials string in your Optimove preference center settings screen.

**Important:** You'll also need to provide your Optimove credentials for the preference center feature to work.

```swift
Optimove.initialize(this, new OptimoveConfig.Builder(
            "optimoveCredentials",
            "optimobileCredentials")
            .enablePreferenceCenter("preferenceCenterCredentials")
            .build());
```

## Delayed Initialization 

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

## Retrieving and Updating Customer Preferences

To manage preferences using the Optimove SDK, you can retrieve and update preferences asynchronously. Below is a step-by-step guide, along with examples for both retrieving and updating preferences.

### Retrieving a List of Preferences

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

This code attempts to retrieve the preferences asynchronously. Depending on the result, it updates the `preferences` property or sets an appropriate error message.

### Example for Getting and Logging a List of Preferences

Here’s an example using the `getPreferencesAsync` method to log the preferences:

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

This code updates the user's preferences with the specified `topicId` and subscribed channels, then retrieves the updated preferences if the update is successful.