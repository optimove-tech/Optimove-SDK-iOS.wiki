## Location Tracking

You can send to Optimove location updates and use this to trigger events such as push notifications when an install enters a geofence.

Once you have set up location updates from the OS (check sample below), you can send them to Optimove like so:


```swift
Optimove.shared.sendLocationUpdate(location: location);
```

## Beacon Detection

You can send to Optimove beacon proximity updates and use these to trigger a campaign when an install is in proximity to a beacon.

### iBeacon Detection

You can notify our services of proximity to a detected iBeacon as follows.

```swift
Optimove.shared.trackIBeaconProximity(beacon: CLBeacon);
```

### Eddystone Beacon Detection

The Optimove SDK provides a helper method to notify our services of proximity to a detected Eddystone beacon.

```swift
Optimove.shared.trackEddystoneBeaconProximity(hexNamespace: hexNamespace, hexInstance: hexInstance, distanceMeters: distanceMeters);
```

Note, Eddystone beacon detection on iOS has limitations. For example, many of Core Bluetooth tasks are disabled when your app is in the background or in a suspended state.


## Samples

### Location tracking

There are multiple ways to achieve location tracking. The code samples below serve as an approximate example to get you started. They are _not_ a working solution.


