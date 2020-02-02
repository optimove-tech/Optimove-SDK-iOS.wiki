> This instruction is written for Xcode 11. If you are using Xcode 10, please, use another [instruction](Installation-via-Carthage-for-Xcode-10).

1. If you haven't already, install [Carthage](https://github.com/Carthage/Carthage#installing-carthage)

2. Create or update a Cartfile:

    ``` bash
    github "optimove-tech/Optimove-SDK-iOS"
    ```

3. Run `carthage update`.

4. Choose a target for adding Optimove in an Xcode project.

5. Add the SDK to **Frameworks, Libraries, and Embedded Content** by dragging the new components from `Carthage/Build/iOS` and `Carthage/Build/iOS/Static`, or selecting through UI.

> Please, do not add `OptimoveNotificationServiceExtension.framework` to your Notification Service Extension. Instead, add this framework to the hosted/main app and double-check that `LD_RUNPATH_SEARCH_PATHS` of your Notification Service Extension contains `@executable_path/../../Frameworks`.

An example list of the added dependencies:
![The list of frameworks](images/frameworks.png)

6. Add a ***New Copy Files Phase*** for the **App** target's ***Build Phases***, name it `Carthage`.

- 6.1. Add shell script to the Carthage's `copy-framework` phase:

    ``` bash
        /usr/local/bin/carthage copy-frameworks
    ```

7. On this step, you could use separated lines for input/output files, but for this tutorial, we will describe a list file. Create `.xcfilelist` files according to steps `9.1` and `9.2`. Or use already prepared `.xcfilelist` files from [source](https://github.com/optimove-tech/Optimove-SDK-iOS-Source-Code).

- 7.1. Add an `input.xcfilelist` file path under ***Input Files Lists***. File has to contain:

    ``` bash
    $(SRCROOT)/Carthage/Build/iOS/MatomoTracker.framework
    $(SRCROOT)/Carthage/Build/iOS/OptimoveCore.framework
    $(SRCROOT)/Carthage/Build/iOS/OptimoveNotificationServiceExtension.framework
    ```

- 7.2. Add an `output.xcfilelist` file path under ***Output Files Lists***. File has to contain:

    ``` bash
    $(BUILT_PRODUCTS_DIR)/$(FRAMEWORKS_FOLDER_PATH)/MatomoTracker.framework
    $(BUILT_PRODUCTS_DIR)/$(FRAMEWORKS_FOLDER_PATH)/OptimoveCore.framework
    $(BUILT_PRODUCTS_DIR)/$(FRAMEWORKS_FOLDER_PATH)/OptimoveNotificationServiceExtension.framework
    ```

![Carthage copy-frameworks](images/carthage-copy-frameworks.png)
 
> - Note that you shouldn't add the OptimoveSDK to the Carthage build phase (`copy-frameworks`). The framework include static library that are linked at build time

> **Important Note**:
> Use the `~>` operator to get the latest, backward-compatible, Optimove SDK seamlessly. Every time you'd run `cart update`, you'll get the latest stable version.
