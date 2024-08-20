## Enable Preference Center

#### Standard Initialization 

To enable the preference center functionality, follow these steps:
1. Find the preference center credentials string in your Optimove preference center settings screen.
2. Enable preference center like so:

```swift
Optimove.initialize(this, new OptimoveConfig.Builder(
            "optimoveCredentials",
            "optimobileCredentials")
            .enablePreferenceCenter("preferenceCenterCredentials")
            .build());
```
**Important:** You'll need to provide your Optimove credentials for the preference center feature to work.

#### Delayed Initialization 

Similar to [here](https://github.com/optimove-tech/Optimove-SDK-iOS/wiki/Initializing-the-SDK#delaying-sdk-configuration) you can finish feature initialization later, for example, when your dynamically loaded credentials become available.

1. Add preference center to the list of desired features in the config builder. Note that `.optimove` needs to be included in the set of features for the preference center to work:

```swift
let builder = OptimoveConfigBuilder(
  features: [.optimove, .preferenceCenter]
)
```

2. Retrieve the `preferenceCenterCredentials` string from your Optimove preference center settings screen.
3. Pass this string along with your other credentials in the `Optimove.setCredentials()` method as shown below:

```swift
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
    case .errorNotConfigured: ...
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
    case .errorNotConfigured: ...
    case .error: ...
  }
}, updates: [OptimovePC.PreferenceUpdate])
```

___
## Complete Example: Getting, Updating, and Setting Preferences
Here’s a full example that demonstrates how to get customer preferences, update them, and then set the updated preferences.

```swift
var preferences: OptimovePreferences?

// Step 1: Get customer preferences
try OptimovePreferenceCenter.getInstance().getPreferencesAsync { result, fetchedPreferences in
    switch result {
        case .success(let fetchedPreferences):
            preferences = fetchedPreferences
            
            // Example: Log the existing preferences
            for topic in fetchedPreferences.customerPreferences {
                print("Topic ID: \(topic.id)")
                print("Name: \(topic.name)")
                print("Description: \(topic.description)")
                print("Subscribed Channels: \(topic.subscribedChannels)")
            }

        case .errorUserNotSet:
            // Handle the case where the user is not set
        case .errorNotConfigured:
            // Handle the case where the preference center is not configured
        case .error(let error):
            // Handle other errors
    }
}

// Step 2: Update preferences - let's assume we want to subscribe the customer to SMS and Mail for the first topic
if let preferences = preferences {
    let updates = [
        OptimovePC.PreferenceUpdate(
            id: preferences.customerPreferences[0].id, 
            subscribedChannels: [.sms, .mail]
        )
    ]

    // Step 3: Set the updated preferences
    try? OptimovePreferenceCenter.getInstance().setCustomerPreferencesAsync(completion: { setResult in
        switch setResult {
            case .success:
                // Handle successful update
            case .errorUserNotSet:
                // Handle the case where the user is not set
            case .errorNotConfigured:
                // Handle the case where the preference center is not configured
            case .error(let error):
                // Handle other errors
                print("Error updating preferences: \(error.localizedDescription)")
        }
    }, updates: updates)
} else {
    print("Preferences have not been fetched yet.")
}
```