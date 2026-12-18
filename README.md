<p align="center">
  <img src="https://raw.githubusercontent.com/transistorsoft/assets/master/images/logos/transistor/transistor-logo-panel-react-native.svg" alt="Background Fetch for React Native" width="635">
</p>

react-native-background-fetch &middot; [![npm](https://img.shields.io/npm/dm/react-native-background-fetch.svg)]() [![npm](https://img.shields.io/npm/v/react-native-background-fetch.svg)]()
==============================================================================

By [**Transistor Software**](http://transistorsoft.com), creators of [**React Native Background Geolocation**](http://www.transistorsoft.com/shop/products/react-native-background-geolocation)

------------------------------------------------------------------------------

Background Fetch is a *very* simple plugin which attempts to awaken an app in the background about **every 15 minutes**, providing a short period of background running-time.  This plugin will execute your provided `callbackFn` whenever a background-fetch event occurs.

There is **no way** to increase the rate which a fetch-event occurs and this plugin sets the rate to the most frequent possible &mdash; you will **never** receive an event faster than **15 minutes**.  The operating-system will automatically throttle the rate the background-fetch events occur based upon usage patterns.  Eg: if user hasn't turned on their phone for a long period of time, fetch events will occur less frequently or if an iOS user disables background refresh they may not happen at all.

:new: Background Fetch now provides a [`scheduleTask`](https://fetch.transistorsoft.com/react-native/BackgroundFetch#scheduletask) method for scheduling arbitrary "one-shot" or periodic tasks.

### iOS
- There is **no way** to increase the rate which a fetch-event occurs and this plugin sets the rate to the most frequent possible &mdash; you will **never** receive an event faster than **15 minutes**.  The operating-system will automatically throttle the rate the background-fetch events occur based upon usage patterns.  Eg: if user hasn't turned on their phone for a long period of time, fetch events will occur less frequently.
- [`scheduleTask`](https://fetch.transistorsoft.com/react-native/BackgroundFetch#scheduletask) seems only to fire when the device is plugged into power.
- :warning: When your app is **terminated**, iOS *no longer fires events* &mdash; There is *no such thing* as **`stopOnTerminate: false`** for iOS.
- iOS can take *days* before Apple's machine-learning algorithm settles in and begins regularly firing events.  Do not sit staring at your logs waiting for an event to fire.  If your [*simulated events*](https://fetch.transistorsoft.com/react-native/debugging) work, that's all you need to know that everything is correctly configured.
- If the user doesn't open your *iOS* app for long periods of time, *iOS* will **stop firing events**.

### Android
- The Android plugin provides a [HeadlessJS](https://reactnative.dev/docs/headless-js-android) implementation allowing you to continue handling events even after app-termination (see [`enableHeadless`](https://fetch.transistorsoft.com/react-native/BackgroundFetchConfig#enableheadless)).

-------------------------------------------------------------

# Contents

- :wrench: [Setup Guide](https://fetch.transistorsoft.com/react-native/setup)
- :books: [API Documentation](https://fetch.transistorsoft.com/react-native/BackgroundFetch)
- :rocket: [Examples](https://fetch.transistorsoft.com/react-native/examples)
- :beetle: [Debugging](https://fetch.transistorsoft.com/react-native/debugging)
- :open_file_folder: [Example App](./example)

## Installing the plugin

### With *Expo*

```bash
$ npx expo install react-native-background-fetch
```

### With `yarn`

```bash
$ yarn add react-native-background-fetch
```

### With `npm`
```bash
$ npm install --save react-native-background-fetch
```

### iOS: CocoaPods

At the top of `ios/Podfile`, add Transistor Software's specs repo and CocoaPods trunk, then run `pod install` in `ios/`:

```ruby
source 'https://specs.transistorsoft.com/'
source 'https://cdn.cocoapods.org/'
```

CocoaPods trunk has accepted no new versions since December 2, 2026, so TSBackgroundFetch versions after 4.2.1 are published to Transistor Software's own specs repo. Without the first line, CocoaPods stays on TSBackgroundFetch 4.2.1, with no error or warning. Keep the second line too: once a Podfile names a source, CocoaPods stops adding trunk by itself. Transistor Software's background-geolocation setup adds the same two lines: a Podfile that has them already needs nothing more. In an existing app, run `pod update TSBackgroundFetch` once, in `ios/`, to take the latest version: `pod install` keeps the one in `Podfile.lock`.

`https://specs.transistorsoft.com/` is a CocoaPods CDN, like trunk's: `pod` downloads only the index files and podspecs it needs instead of cloning a git repo. `pod install` may warn *Found multiple specifications for `TSBackgroundFetch (4.2.1)`*: trunk and the CDN hold identical copies of 4.2.1, so the warning is harmless.

**Already using `source 'https://github.com/transistorsoft/Specs.git'`?** It serves the same podspecs and keeps working. To move to the CDN, replace that line with the one above and run `pod update TSBackgroundFetch` once, in `ios/`: until then, `pod install` keeps your `Podfile.lock` on the git URL.

Expo apps don't edit `ios/Podfile`: `npx expo prebuild` writes it. React Native's Swift Package Manager app mode needs neither line.

### iOS: one package manager

Get TSBackgroundFetch from one package manager only: CocoaPods or React Native's Swift Package Manager app mode, never both in one app. An app that gets it from both carries two copies, which can crash it at launch. Expo apps use CocoaPods.

`react-native-background-geolocation` gets TSBackgroundFetch too: use its 5.9.0 or later. From 5.9.0 it ships `ios/Package.swift`, so in Swift Package Manager app mode both plugins share one TSBackgroundFetch. Its earlier versions require TSBackgroundFetch 4.1 or earlier, which this plugin no longer accepts.

## Licence

The MIT License

Copyright (c) 2013 Chris Scott, Transistor Software <chris@transistorsoft.com>
http://transistorsoft.com

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
