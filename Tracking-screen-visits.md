# Screen Visits

To track which screens the user has visited in your app, call one of the overloads of `reportScreenVisit` methods of the Optimove singleton after the SDK has been successfully initialized:

```swift
    Optimove.shared.reportScreenVisit(
        screenTitle: String,
        screenCategory: String?
    )
```

> - **screenTitle**: Represent the current scene
> - **screenCategory**: (Optional) Adds the scene category it belongs to

## Simple screen path snippet example

To report a screen title:

```swift
Optimove.shared.reportScreenVisit(
        screenTitle: "<YOUR_TITLE>",
        screenCategory: "<OPTIONAL: YOUR_CATEGORY>"
    )
```
