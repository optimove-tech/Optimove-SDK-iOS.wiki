1. If you haven't already, use [this](https://guides.cocoapods.org/using/using-cocoapods.html#creating-a-new-xcode-project-with-cocoapods) guide to adding Cocoapods to your project.
2. Open your `Podfile`
3. Locate your App's `target` declaration
4. Add the `OptimoveSDK` to the target's dependencies list: `pod 'OptimoveSDK', '~> 2.0'`
    `Podfile` code snippet:

    ```ruby
    platform :ios, '10.0'
    # Update "target" accordingly to support silent minor upgrades
    target '<YOUR_TARGET_NAME>' do
        use_frameworks!
        pod 'OptimoveSDK', '~> 2.0'
    end
    ```

5. From your terminal, run `pod install`
6. Cocoapods will generate a **_Workspace_** file `*.xcworkspace` - use this workspace file from now on
