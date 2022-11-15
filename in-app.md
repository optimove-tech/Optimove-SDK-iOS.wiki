## Enabling In-App Messages

To integrate In-App messaging you only need to configure the SDK to enable the feature during initialization.

```swift
let cfg = OptimoveConfigBuilder(optimoveCredentials: "<YOUR_OPTIMOVE_CREDENTIALS>", optimobileCredentials: "<YOUR_OPTIMOVE_MOBILE_CREDENTIALS>")
    .enableInAppMessaging(inAppConsentStrategy: InAppConsentStrategy.autoEnroll)
    .build()
Optimove.initialize(config: cfg)
```

This configuration will automatically enroll all your app users to be reachable by In-App messages, the SDK will automatically present and track opens.

## Managing In-App User Consent

If you would like your users to opt-in to receive In-App messages you can configure the SDK during initialization to make opt-in explicit by setting the strategy, then calling the SDK helper to manage their consent.

```swift
let cfg = OptimoveConfigBuilder(optimoveCredentials: "<YOUR_OPTIMOVE_CREDENTIALS>", optimobileCredentials: "<YOUR_OPTIMOVE_MOBILE_CREDENTIALS>")
    .enableInAppMessaging(inAppConsentStrategy: InAppConsentStrategy.explicitByUser)
    .build()
Optimove.initialize(config: cfg)

// Call this method to update consent based on user preferences / settings screen etc.
OptimoveInApp.getInstance().updateConsentForUser(true);
```

## Deep-linking for In-App

In-App messages allow you to hand-off to native application screens via deep-linking action buttons. When tapped, these buttons pass control to the defined deep-link handler, including their defined data payload (configured in the In-App message composer for the action button).

If you want to handle deep-links with custom data payloads as part of an In-App message you can add a handler block to your configuration options during SDK initialization.

```swift
let cfg = OptimoveConfigBuilder(optimoveCredentials: "<YOUR_OPTIMOVE_CREDENTIALS>", optimobileCredentials: "<YOUR_OPTIMOVE_MOBILE_CREDENTIALS>")
    .enableInAppMessaging(inAppConsentStrategy: InAppConsentStrategy.autoEnroll)
    .setInAppDeepLinkHandler(inAppDeepLinkHandlerBlock: { buttonPress in
        let deepLink = buttonPress.deepLinkData
        let messageData = buttonPress.messageData

        // TODO: Inspect the deep link & message data to perform relevant action
    })
    .build()

Optimove.initialize(config: cfg)
```

## Using the In-App Inbox

In-app messages can optionally be persisted in a user-level inbox for later retrieval. This allows you to build features such as loyalty rewards or expiring coupons into your app. Regardless of whether they are stored in the inbox, the maximum amount of in-apps stored on a device is 50 (the oldest messages exceeding this limit will be evicted).

### Retrieve messages

To retrieve a list of messages from the user's inbox and present the first in the list, see the following example:

```swift
let inboxItems = OptimoveInApp.getInboxItems()
OptimoveInApp.presentInboxMessage(item: inboxItems[0])
```

### Mark as read

To mark a single or all inbox messages as read:

```swift
//single
let inboxItems = OptimoveInApp.getInboxItems()
OptimoveInApp.markAsRead(item: inboxItems[0])

//all
OptimoveInApp.markAllInboxItemsAsRead()
```

### Delete message

You can also delete an in-app message from inbox:

```swift
let inboxItems = OptimoveInApp.getInboxItems()
OptimoveInApp.deleteMessageFromInbox(item: inboxItems[0]);
```

### Inbox updated handler

In order to be notified when inbox changes you may set up a handler. The handler fires on the main thread when one of the following happens to an in-app with inbox:

- message fetched from server
- message opened
- message marked as read
- message deleted
- message evicted (expires or limit of stored messages exceeded)

You can use it as follows:

```swift
OptimoveInApp.setOnInboxUpdated(inboxUpdatedHandlerBlock: {() -> Void in
    let inboxItems = OptimoveInApp.getInboxItems()

    //refresh your inbox
});
```

> Note, you can do `OptimoveInApp.setOnInboxUpdated(inboxUpdatedHandlerBlock: nil)` when you stop being interested in inbox updates.

### Get inbox summary

You can retrieve inbox summary as follows:

```swift
 OptimoveInApp.getInboxSummaryAsync(inboxSummaryBlock: {(summary:InAppInboxSummary?) -> Void in
    if let inboxSummary = summary {
        print("total: \(inboxSummary.totalCount) unread: \(inboxSummary.unreadCount)")
    }
});
```

The method runs asynchronously and calls back on the main thread.

### Get inbox item's image URL

Each inbox item may have an image associated with it. `getImageUrl` returns a URL to the image of specified width or `nil` if there is no image.

```swift
let inboxItems = OptimoveInApp.getInboxItems()

// Default width is 300px
let url = inboxItems[0].getImageUrl();

// Get URL to a 200px wide image
let url = items[0].getImageUrl(width: 200);
```
