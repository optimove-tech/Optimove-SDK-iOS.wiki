## Troubleshooting

#### Notification pictures are not showing

Make sure you have added NotificationServiceExtension and set up app groups as described [here](https://github.com/optimove-tech/Optimove-SDK-iOS/wiki/push-advanced#supporting-push-delivery-tracking-dismissed-tracking-and-badges).

#### No push open metrics

If you are setting `UNUserNotificationCenter.current().delegate`, you may be overriding the one from Optimove. You can

- verify this is the case by not setting your delegate temporarily
- check if functionality you are after is achievable with optimove handlers (e.g. `setPushOpenedHandler`, `setPushReceivedInForegroundHandler`)
- if not, append desired logic instead of overriding it. For example, you can either call our delegate from your delegate or copy relevant bits doing open tracking