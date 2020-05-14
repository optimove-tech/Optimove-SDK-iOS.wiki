# Setup

1. Add the `Optimove-SDK-iOS` dependency with [instruction](https://developer.apple.com/documentation/xcode/adding_package_dependencies_to_your_app).

2. The Main app should have dependencies:
    * `OptimoveSDK`
    * `OptimoveNotificationServiceExtension`

3. The Notification Service Extension should have dependency:
   * `OptimoveNotificationServiceExtension`

## Important note

In Notification Service Extension:

1. Under `Build Phases` find `Embed Frameworks` that contains `OptimoveNotificationServiceExtension` and change:

    * Destination to `Product Directory`
    * Subpath to `../../Frameworks`

2. Under `Build Setting`:

    * Add to `LD_RUNPATH_SEARCH_PATHS` the value `@executable_path/../../Frameworks`

This is workaround to prevent an error `Invalid bundle. The bundle '*.appex' contains disallowed file 'Frameworks'.`
