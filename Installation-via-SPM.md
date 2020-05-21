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

8. Got to `General` for the notification service extension target (.appex).
9. Verify that in the `Frameworks and Libraries` section the `OptimoveNotificationServiceExtension` framework has the status `Do Not Embed`.
![Appex general](images/spm-nse-general.png)

10. Go to the `Build Settings` for the notification service extension.
11. Add value `@executable_path/../../Frameworks` for the `LD_RUNPATH_SEARCH_PATHS` key.

These settings must be satisfied to prevent an error `Invalid bundle. The bundle '*.appex' contains disallowed file 'Frameworks'`.
