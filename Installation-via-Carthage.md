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

6. Since OptimoveSDK uses [Firebase](https://github.com/firebase/firebase-ios-sdk) dependencies, you will find a lot of implicitly added dependencies from Google. Make sure that all of them marked as `Do not Embed` because they are static frameworks.

- 6.1 [Delete Firebase.framework](https://github.com/firebase/firebase-ios-sdk/issues/911#issuecomment-372455235) from **Frameworks, Libraries, and Embedded Content**.

An example list of the added dependencies: 
[![Screen-Shot-2019-10-27-at-11-06-47.png](https://i.postimg.cc/G2rdRH4j/Screen-Shot-2019-10-27-at-11-06-47.png)](https://postimg.cc/bG6KHYHG)

7. Add the `-ObjC` flag to `OTHER_LDFLAGS` in **Build Settings** for the **App** target.

> - Additionally can verify Firebase dependency components installation [here](https://github.com/firebase/firebase-ios-sdk/blob/master/Carthage.md).

> **Important Note**:
> Use the `~>` operator to get the latest, backward-compatible, Optimove SDK seamlessly. Every time you'd run`cart update`, you'll get the latest stable version.
