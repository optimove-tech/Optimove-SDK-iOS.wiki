# Multiple application environments

Optimove supports multiple application environments to allow you to send your SDK log details to Optimove during integration phase.

## Enabling Staging Environment

You will require to a flag to mark the specific `Build Configuration`s in order to represent the app's _Staging_ environment. This flag is added to your App Target's **Build Setting** as follows:

1. Click the plus icon on the top bar and click **Add User-Defined Setting**:
    [![Screen-Shot-2019-06-26-at-18-02-52.png](https://i.postimg.cc/7hrpPG81/Screen-Shot-2019-06-26-at-18-02-52.png)](https://postimg.cc/PpK62qqN)
2. Set the setting's name to `OPTIMOVE_CLIENT_STG_ENV` under `User-Defined`
3. For the appropriate `Build Configuration` (e.g Debug) set the value to `true`, while the rest (e.g. Release) should be `false`. For example:
    [![Screen-Shot-2019-06-26-at-18-08-33.png](https://i.postimg.cc/mg9CCt01/Screen-Shot-2019-06-26-at-18-08-33.png)](https://postimg.cc/0z8zq259)
4. Add an entry to your App's `Info.plist` file with the key `OPTIMOVE_CLIENT_STG_ENV` and the value that is determined during build time to match your app's build settings: `$(OPTIMOVE_CLIENT_STG_ENV)`. For example:
[![Screen-Shot-2019-08-07-at-9-35-23.png](https://i.postimg.cc/sgdJpcfT/Screen-Shot-2019-08-07-at-9-35-23.png)](https://postimg.cc/nC27xqDm)

> The SDK considers a _Staging_ environment as follows:
>
> - Safe to collect more metrics about the SDK's performance, disregarding battery/data use conservation
> - This should only be enabled for `Build Configuration`s that are in _Staging_ which is the `Build Configuration` you are sharing with Optimove Product Integration team during integration (and not your development environment)
