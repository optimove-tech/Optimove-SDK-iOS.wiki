## Enable Preference Center

To initialize Preference Center you need Preference Center SDK Credentials. You can find them in your Optimove dashboard Preference Center settings. 

> Note, for both delayed and standard initialization, Optimove credentials are also required for the Preference Center to work.

#### Standard Initialization 

Enable Preference Center like so:

```swift
Optimove.initialize(
    with: OptimoveConfigBuilder(
        optimoveCredentials: "",
        optimobileCredentials: ""
    )
    .enablePreferenceCenter(credentials: "")
    .build()
)
```

#### Delayed Initialization 

Similar to [here](https://github.com/optimove-tech/Optimove-SDK-iOS/wiki/Initializing-the-SDK#delaying-sdk-configuration) you can finish feature initialization later, for example, when your dynamically loaded credentials become available.



```swift

let config = OptimoveConfigBuilder(region: .US, features: [.optimove, .optimobile, .preferenceCenter]).build()
Optimove.initialize(with: config)

// time passes...

Optimove.setCredentials(
  optimoveCredentials: yourOptimoveCredentials,
  optimobileCredentials: yourOptimobileCredentials,
  preferenceCenterCredentials: yourPreferenceCenterCredentials
)
```

## Get customer preferences

To fetch a list of customer preferences, use the `getPreferencesAsync` method. Here’s an example implementation: 
```swift
try OptimovePreferenceCenter.getInstance().getPreferencesAsync { result, preferences in
  switch result {
    case .success: ...
    case .errorUserNotSet: ...
    case .errorCredentialsNotSet: ...
    case .error: ...
  }
}
```

#### Preference Properties
**Configured Channels** (the channels configured for the brand group)
```swift
preferences.configuredChannels // e.g. [.sms, .mobilePush]
```
**Customer Preferences**
```swift
preferences.customerPreferences // array of preferences, organised by topic
preferences.customerPreferences[0].id // topic id
preferences.customerPreferences[0].name // topic name
preferences.customerPreferences[0].description // topic description
preferences.customerPreferences[0].subscribedChannels // channels the customer is subscribed to, e.g. [.sms, .push]
```

## Set customer preferences
For updating customer preferences use `setCustomerPreferencesAsync`: 

```swift
try OptimovePreferenceCenter.getInstance().setCustomerPreferencesAsync(completion: { result in
  switch result {
    case .success: ...
    case .errorUserNotSet: ...
    case .errorCredentialsNotSet: ...
    case .error: ...
  }
}, updates: [OptimovePC.PreferenceUpdate])
```

___
## Complete Example: Getting and Setting Preferences

```swift
func fetchAndSetPreferences() {
    var preferences: OptimovePC.Preferences?

    // Fetch preferences asynchronously
    do {
        try OptimovePreferenceCenter.getInstance().getPreferencesAsync { result, fetchedPreferences in
            switch result {
            case .success:
                preferences = fetchedPreferences
                
                // Now that we have preferences, we can proceed with setting them
                if let preferences = preferences {
                    for topic in preferences.customerPreferences {
                        print("Topic ID: \(topic.id)")
                        print("Name: \(topic.name)")
                        print("Description: \(topic.description)")
                        print("Subscribed Channels: \(topic.subscribedChannels)")
                    }

                    // Prepare updates to customer preferences
                    let updates = [
                        OptimovePC.PreferenceUpdate(
                            topicId: preferences.customerPreferences[0].id,
                            // Note: You can only subscribe to channels that are configured
                            subscribedChannels: [.sms, .mail]
                        ),
                        OptimovePC.PreferenceUpdate(
                            topicId: preferences.customerPreferences[1].id,
                            subscribedChannels: []
                        )
                    ]

                    // Update preferences asynchronously
                    try? OptimovePreferenceCenter.getInstance().setCustomerPreferencesAsync(completion: { setResult in
                        switch setResult {
                        case .success:
                            print("Success: Preferences have been updated successfully.")
                        case .errorUserNotSet:
                            print("Error: Unable to update preferences because the user is not associated. Please set a customer id.")
                        case .errorCredentialsNotSet:
                            print("Error: Unable to update preferences due to missing credentials. Please ensure your credentials are configured correctly.")
                        case .error:
                            print("Error: An issue occurred while updating preferences.")
                        }
                    }, updates: updates)
                }

            case .errorUserNotSet:
                print("Error: No user is associated. The Preference Center requires an associated user. Please set a user.")
            case .errorCredentialsNotSet:
                print("Error: Credentials are not set. Please check your credentials configuration.")
            case .error:
                print("Error: An issue occurred while fetching preferences. Please check the logs for more details.")
            }
        }
    } catch {
        print("Exception: \(error.localizedDescription). Please check the stack trace for more details.")
    }
}
```