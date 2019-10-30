> This instruction written for Xcode 11. If you are using Xcode 10, please, use another [instruction](Installation-via-Carthage-for-Xcode-10).

1. If you haven't already, install [Carthage](https://github.com/Carthage/Carthage#installing-carthage)

2. Create or update a Cartfile:

    ``` bash
    github "optimove-tech/Optimove-SDK-iOS"
    ```

3. Run `carthage update`. 
 
4. Choose a target for adding Optimove in an Xcode project.

5. Add the SDK to ***Frameworks, Libraries, and Embedded Content*** by dragging the new components from `Carthage/Build/iOS` and `Carthage/Build/iOS/Static`, or selecting through UI.

> For Xcode 11 users, please do not add `OptimoveNotificationServiceExtension.framework` to your Notification Service Extension. Add this framework to the hosted/main app and double-check that `LD_RUNPATH_SEARCH_PATHS` of your Notification Service Extension contains `@executable_path/../../Frameworks`.

6. Since OptimoveSDK uses [Firebase](https://github.com/firebase/firebase-ios-sdk) dependencies, you will find a lot of implicitly added dependencies from Google. Make sure that all of them mark as `Do not Embed`, because they are static frameworks.

- 6.1 [Delete Firebase.framework](https://github.com/firebase/firebase-ios-sdk/issues/911#issuecomment-372455235) from ***Frameworks, Libraries, and Embedded Content***.
[![Screen-Shot-2019-10-27-at-11-06-47.png](https://i.postimg.cc/G2rdRH4j/Screen-Shot-2019-10-27-at-11-06-47.png)](https://postimg.cc/bG6KHYHG)

7. Add the `-ObjC` flag to `OTHER_LDFLAGS` in ***Build Settings*** for the **App** target.
8. Add a ***New Copy Files Phase*** for the **App** target's ***Build Phases***, name it `Carthage`.

- 8.1. Add shell script to the Carthage's `copy-framework` phase:

    ``` bash
        /usr/local/bin/carthage copy-frameworks
    ```

9. On this step you could use separated lines for input/output files, but for this tutorial we will describe a list file. Create `.xcfilelist` files according steps `9.1` and `9.2`. Or use already prepared `.xcfilelist` files from [source](https://github.com/optimove-tech/Optimove-SDK-iOS-Source-Code).

- 9.1. Add an `input.xcfilelist` file path under ***Input Files Lists***. File has to contain:

    ``` bash
    $(SRCROOT)/Carthage/Build/iOS/MatomoTracker.framework
    $(SRCROOT)/Carthage/Build/iOS/OptimoveCore.framework
    $(SRCROOT)/Carthage/Build/iOS/OptimoveNotificationServiceExtension.framework
    ```

- 9.2. Add an `output.xcfilelist` file path under ***Output Files Lists***. File has to contain:

    ``` bash
    $(BUILT_PRODUCTS_DIR)/$(FRAMEWORKS_FOLDER_PATH)/MatomoTracker.framework
    $(BUILT_PRODUCTS_DIR)/$(FRAMEWORKS_FOLDER_PATH)/OptimoveCore.framework
    $(BUILT_PRODUCTS_DIR)/$(FRAMEWORKS_FOLDER_PATH)/OptimoveNotificationServiceExtension.framework
    ```

[![carthage-copy-framework-phase.png](https://i.postimg.cc/43C2Pm75/carthage-copy-framework-phase.png)](https://postimg.cc/qNLGMBGh)
 
> - Note that you shouldn't add the OptimoveSDK and all Firebase frameworks to the Carthage build phase (`copy-frameworks`). The frameworks include static libraries that are linked at build time. More about [Firebase Carthage](https://github.com/firebase/firebase-ios-sdk/blob/master/Carthage.md).
> - Additionally can verify Firebase dependency components installation [here](https://github.com/firebase/firebase-ios-sdk/blob/master/Carthage.md).
>

> **Important Note for Cocoapods and Carthage**:
> Use the `~>` operator to seamlessly get the latest, backwards-compatible, Optimove SDK. Every time you'd run `pod update` or `cart update` you'll get the latest stable version.
