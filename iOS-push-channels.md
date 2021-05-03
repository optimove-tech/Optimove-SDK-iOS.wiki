Optimove lets marketers assign a particular push notification type to a push template. In order for this feature to work, Optimove must first receive the exact list of push types your application contains.

You can specify push notification channels by calling `Optimove.setAllowedPushNotificationChannels(channels:)` and passing an array of permitted push notification channels for the current user.
For example: `["general", "promotion", "events"]`.

Once this is done please share the exact list and spelling of your notification types to whoever creates Optipush templates at your company so that they can assign the correct types to each template.