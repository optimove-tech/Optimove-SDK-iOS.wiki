# Instruction

1. If you haven't already, use [this](https://guides.cocoapods.org/using/using-cocoapods.html#creating-a-new-xcode-project-with-cocoapods) guide to adding Cocoapods to your project.
2. Open your `Podfile`
3. Locate your App's `target` declaration
4. Update your `Podfile` with the example:

    ```ruby
    platform :ios, '10.0'
    use_frameworks!

    target '<YOUR_APP_NAME>' do
        pod 'OptimoveCore'
        pod 'OptimoveSDK'
    end

    target '<YOUR_NOTIFICATION_SERVICE_EXTENSION_NAME>' do
        pod 'OptimoveCore'
        pod 'OptimoveNotificationServiceExtension'
    end
    ```

5. From your terminal, run `pod install`
6. Cocoapods will generate a **_Workspace_** file `*.xcworkspace` - use this workspace file from now on
