# Embedding the `OptimoveSDK` and `OptimoveNotificationServiceExtension` in you app

1. Open your Xcode project or workspace.
2. Add the `Optimove-SDK-iOS` dependency with [instruction](https://developer.apple.com/documentation/xcode/adding_package_dependencies_to_your_app). And select:

- OptimoveSDK
- OptimoveNotificationServiceExtension

3. Go to the `Build Phases` for the main app (.app).
4. Add the `OptimoveSDK` and `OptimoveNotificationServiceExtension` frameworks to the `Link Binaries With Libraries` list.
![Main build phases](images/spm-main-build-phases.png)

5. Go to the `Build Phases` for the notification service extension target (.appex).
6. Add the `OptimoveNotificationServiceExtension` framework to the `Link Binaries With Libraries` list.
7. Delete the `Embed Frameworks` section.
![Appex build phases](images/spm-nse-build-phases.png)

