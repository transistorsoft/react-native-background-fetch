# Expo Setup

```bash
npx expo install react-native-background-fetch
```

### :open_file_folder: **`app.json`**

- Add the following to __`plugins`__:

```diff
{
  "expo": {
    "name": "your-app-name",
    "plugins": [
+     "react-native-background-fetch"
    ]
  }
}
```

- Add the following __`UIBackgroundModes`__ and __`BGTaskSchedulerPermittedIdentifiers`__ to the __`ios.infoPlist`__ section:


```diff
{
  "expo": {
    "name": "your-app-name",
    "plugins": [
      "react-native-background-fetch"
    ],
    "ios": {
+     "infoPlist": {
+       "UIBackgroundModes": [
+         "fetch",
+         "processing"
+       ],
+       "BGTaskSchedulerPermittedIdentifiers": [
+         "com.transistorsoft.fetch"
+       ]
+     }
    }
  }
}
```

- If you intend to execute your own custom tasks via **`BackgroundFetch.scheduleTask`**, you must add those custom identifiers as well to the __`BGTaskSchedulerPermittedIdentifiers`__.  For example, if you intend to execute a custom **`taskId: 'com.transistorsoft.customtask'`**, you must add the identifier **`com.transistorsoft.customtask`** to `BGTaskSchedulerPermittedIdentifiers`:

```diff
  "BGTaskSchedulerPermittedIdentifiers": [
    "com.transistorsoft.fetch",
+   "com.transistorsoft.customtask"
  ]
```

:warning: A task identifier can be any string you wish, but it's a good idea to prefix them now with `com.transistorsoft.` &mdash;  In the future, the `com.transistorsoft` prefix **may become required**.

```javascript
BackgroundFetch.scheduleTask({
  taskId: 'com.transistorsoft.customtask',
  delay: 60 * 60 * 1000  //  In one hour (milliseconds)
});
```

### Expo SDK 50: the specs repo

CocoaPods trunk has taken no new versions since December 2, 2026, so TSBackgroundFetch releases after 4.2.1 are published to Transistor Software's specs repo. From 4.5.2, this plugin adds that repo for TSBackgroundFetch during `expo prebuild`: Expo SDK 51 and later need nothing more.

Expo SDK 50 ignores the plugin's entry and stays on TSBackgroundFetch 4.2.1. To take a later release, add the entry yourself, to [`expo-build-properties`](https://docs.expo.dev/versions/latest/sdk/build-properties/)' `ios.extraPods`:

```diff
{
  "expo": {
    "plugins": [
      "react-native-background-fetch",
+     [
+       "expo-build-properties",
+       {
+         "ios": {
+           "extraPods": [
+             {
+               "name": "TSBackgroundFetch",
+               "source": "https://specs.transistorsoft.com/"
+             }
+           ]
+         }
+       }
+     ]
    ]
  }
}
```

`https://specs.transistorsoft.com/` is the specs repo's CocoaPods CDN. An entry that names its git URL, `https://github.com/transistorsoft/Specs.git`, serves the same podspecs and keeps working. To move it to the CDN, change its `source` to the one above and run `npx expo prebuild` again: for a pod with its own source, `pod install` moves the pod to the new one.

### Re-build

You must rebuild your Android app for the added plugins to be evaluated.

- If you're developing locally:

```bash
npx expo prebuild
```

- If you're using *Expo EAS*:
```bash
eas build --profile development --platform android
```


