## Troubleshooting

#### Notification pictures are not showing

Make sure you have added NotificationServiceExtension and set up app groups as described [here](https://github.com/optimove-tech/Optimove-SDK-iOS/wiki/push-advanced#supporting-push-delivery-tracking-dismissed-tracking-and-badges).

#### No push open metrics

If you are setting `UNUserNotificationCenter.current().delegate`, you may be overriding the one from Optimove. You can

- verify this is the case by not setting your delegate temporarily
- check if functionality you are after is achievable with optimove handlers (e.g. `setPushOpenedHandler`, `setPushReceivedInForegroundHandler`)
- if not, append desired logic instead of overriding it. For example, you can either call our delegate from your delegate or copy relevant bits doing open tracking

#### Common APNs errors

For more information, including error codes, refer to the [Apple documentation](https://developer.apple.com/documentation/usernotifications/handling-notification-responses-from-apns#Understand-error-codes)

| Error message                                                | Meaning                                                                                                                                                                                                                                                                                                          |
|--------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Post https://api.push.apple.com...`                         | Expired iOS certificate. Replace it following the instructions [here](https://github.com/optimove-tech/Optimove-SDK-iOS/wiki/push-setup#generate-credentials). Note that p8 keys are refreshed automatically.                                                                       |
| `Unable to connect to 'ssl://gateway.push.apple.com...`      | Expired iOS certificate. Replace it following the instructions [here](https://github.com/optimove-tech/Optimove-SDK-iOS/wiki/push-setup#generate-credentials). Note that p8 keys are refreshed automatically.                                                                       |
| `BadDeviceToken`                                             | Token mismatch (possibly using other apps token for production app or vice versa).                                                                                                                                                                                                                               |
| `DeviceTokenNotForTopic`                                     | The app push certificate and bundle ID are mismatched. Verify that the bundle ID saved in OptiMobile ([Mobile Push Notifications Configuration](https://academy.optimove.com/hc/en-us/articles/8800625790109-Mobile-Push-Notifications-Configuration)) matches the bundle ID in the application source code. Check that your APNS certificate is a Sandbox & Production certificate and that the bundle id matches that of your XCode project. |
| `TooManyRequests`                                            | Too many requests were made consecutively to the same device token.                                                                                                                                                                                                                                             |
| `BadExpirationDate`                                          | The apns-expiration value is invalid.                                                                                                                                                                                                                                                                           |
| `BadCertificate`                                             | The certificate is invalid.                                                                                                                                                                                                                                                                                     |
| `BadCertificateEnvironment`                                  | The client certificate is for the wrong environment.                                                                                                                                                                                                                                                            |
| `ExpiredProviderToken`                                       | The provider token is stale, and a new token should be generated.                                                                                                                                                                                                                                               |
| `PayloadTooLarge`                                            | The message payload is too large. Contact Optimobile team.                                                                                                                                                                                                                                                      |
