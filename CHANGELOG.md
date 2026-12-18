# CHANGELOG

## Unreleased
* [Changed] [iOS] Expo: the config plugin gives TSBackgroundFetch's specs repo as its CocoaPods CDN, `https://specs.transistorsoft.com/`, in place of its git URL, `https://github.com/transistorsoft/Specs.git`. Both serve the same podspecs; with the CDN, `pod` downloads only the files it needs instead of cloning a git repo. An `extraPods` entry for TSBackgroundFetch already in `ios/Podfile.properties.json`, written by 4.5.2's prebuild or by you, is left as it is and keeps working: `npx expo prebuild --clean` moves it to the CDN. With Expo SDK 50, the `expo-build-properties` entry can name the CDN too: `{ "name": "TSBackgroundFetch", "source": "https://specs.transistorsoft.com/" }` (WO-001)

## 4.5.2 &mdash; 2026-12-17
* [Changed] [Android] `configure()` resolves the status `status()` answers: `BackgroundFetch.STATUS_DENIED` (1) when the user has restricted the app's background activity (Android 9+), else `STATUS_AVAILABLE` (2). It resolved `STATUS_AVAILABLE` always. It still schedules the fetch, and does not reject as on iOS: from about a minute after a restricted app leaves the foreground, Android holds its fetch events, and delivers them once the user lifts the restriction. `status()` answers `STATUS_DENIED` from tsbackgroundfetch 4.1.2, which the plugin's `4.1.+` default picks up. ([#583](https://github.com/transistorsoft/react-native-background-fetch/issues/583)) (WO-015)
* [Changed] [iOS] Expo: the config plugin adds TSBackgroundFetch's specs repo, `https://github.com/transistorsoft/Specs.git`, to the app's CocoaPods sources. CocoaPods trunk has taken no new versions since 2026-12-02, so TSBackgroundFetch releases after 4.2.1 are published there. With Expo SDK 51 and later, `npx expo prebuild` needs no `extraPods` entry for TSBackgroundFetch; an entry of yours is left as it is. With Expo SDK 50, add `{ "name": "TSBackgroundFetch", "source": "https://github.com/transistorsoft/Specs.git" }` to `expo-build-properties`' `ios.extraPods` to take a release after 4.2.1 (WO-001)
* [iOS] TSBackgroundFetch releases after 4.2.1 reach CocoaPods apps only through Transistor Software's specs repo: CocoaPods trunk has taken no new versions since 2026-12-02. At the top of `ios/Podfile`, add
  ```ruby
  source 'https://github.com/transistorsoft/Specs.git'
  source 'https://cdn.cocoapods.org/'
  ```
  then run `pod update TSBackgroundFetch` in `ios/` once. Keep both lines: once a Podfile names a source, CocoaPods stops adding trunk by itself. Without the first, CocoaPods stays on TSBackgroundFetch 4.2.1, with no error or warning. This corrects 4.5.0, which said CocoaPods apps stay on TSBackgroundFetch 4.2.x. A Podfile that has both lines already, for `react-native-background-geolocation`, needs nothing more. (WO-001)
* [iOS] `react-native-background-geolocation` 5.9.0 and later work with this plugin's 4.5.0 and later. They require TSLocationManager 4.9 or later, which accepts TSBackgroundFetch 4.2.1 and any later 4.x, and ship `ios/Package.swift`, so in Swift Package Manager app mode both plugins share one TSBackgroundFetch. An app that uses both can leave 4.4.2: upgrade both plugins, then, with CocoaPods, run `pod update TSLocationManager TSBackgroundFetch` in `ios/` once. This corrects 4.5.0, which said to stay on 4.4.2 and not to use Swift Package Manager app mode with `react-native-background-geolocation`. Get TSBackgroundFetch from one package manager only. (WO-001)

## 4.5.1 &mdash; 2026-12-10
* [Android] Fix the headless task never running on React Native 0.89. With the app terminated, a fetch event logged `Headless task error: null` and your headless task was not called. React Native 0.89 removed `DefaultNewArchitectureEntryPoint.bridgelessEnabled`, which the plugin read to detect the New Architecture, so the plugin fell back to the old bridge's `getReactNativeHost()`, which throws in the New Architecture. ([#584](https://github.com/transistorsoft/react-native-background-fetch/issues/584))

## 4.5.0 &mdash; 2026-11-17
* [Changed] [Android] `stop()` with no argument now cancels every task the SDK holds in the app's running process, as documented: the fetch task and the tasks scheduled with `scheduleTask()`. Until now it stopped only the fetch task on Android, and scheduled tasks kept running. To stop one task, pass its `taskId`. After `stop()`, a task you schedule reaches no `configure()` callback if it fires before you call `configure()` again: that fire is lost, not deferred. (WO-013)
* [Android] A configuration change that recreates the Activity (bold text, font size, or any other change your `android:configChanges` doesn't list) no longer leaves the plugin in headless mode. Until the app next went to the background, every fetch with the app on screen missed the app's `configure()` callback, so with `stopOnTerminate: true` the fetch was stopped and its job cancelled, and with `false` it was left unfinished. (WO-003)
* [iOS] Support React Native's experimental Swift Package Manager app mode (`npx react-native spm`, verified on React Native 0.88.1). The package now ships `ios/Package.swift`, which pulls TSBackgroundFetch from Swift Package Manager. CocoaPods apps keep using the podspec. (WO-001)
* [iOS] Require iOS 15.0 (was 13.4) and TSBackgroundFetch 4.2 or any later 4.x: `~> 4.2` with CocoaPods, `from: "4.2.0"` with Swift Package Manager.
  - React Native 0.76+ already targets 15.1. On older versions, raise `platform :ios` in your Podfile to 15.0.
  - Existing CocoaPods apps locked to TSBackgroundFetch 4.1.1 must run `pod update TSBackgroundFetch`. (WO-001)
* [iOS] Remove the vendored `ios/RNBackgroundFetch/TSBackgroundFetch.xcframework`. It was unused, since the plugin gets TSBackgroundFetch from its pod, and Swift Package Manager refuses to build while it is present. (WO-001)
* [iOS] Get TSBackgroundFetch from one package manager only. Don't use Swift Package Manager app mode together with `react-native-background-geolocation`, which still gets TSBackgroundFetch from CocoaPods.
  - CocoaPods Trunk becomes read-only on 2026-12-02, so CocoaPods apps stay on TSBackgroundFetch 4.2.x after that date. (WO-001)
* [iOS] If your app also uses `react-native-background-geolocation`, stay on 4.4.2, pinned exactly (`"react-native-background-fetch": "4.4.2"`): a `^4.4.2` range installs 4.5.0 on your next `npm update` or fresh install. TSLocationManager 4.8.3, the latest, requires TSBackgroundFetch 4.1.x, so CocoaPods cannot resolve both. Upgrade once a TSLocationManager that accepts TSBackgroundFetch 4.2 is out and your `react-native-background-geolocation` accepts it (5.8.2 takes TSLocationManager 4.8.x only), then run `pod update TSLocationManager TSBackgroundFetch`. (WO-001)
* Require `@transistorsoft/background-fetch-types` 1.0.1 or later. Its 1.0.0 throws `ReferenceError: BackgroundFetch is not defined` when a build loads the package at run time (esbuild, Vite, or Babel or SWC compiling TypeScript one file at a time).

## 4.4.2 &mdash; 2026-04-15
* [Android] Fix headless task race-condition: replace fragile `postDelayed(500)` with `runOnJSQueueThread` to ensure JS bundle is fully evaluated before dispatching the headless task.

## 4.4.1 &mdash; 2026-04-15
* Update native libs for 4.1.0

## 4.4.0 &mdash; 2026-04-14
* [Changed] Migrate to TurboModule architecture.
* [Expo][iOS] Support Expo SDK 55+ (`@main` Swift 6 AppDelegate).
* [Changed] New example apps: bare React Native (RN 0.85+) and Expo (SDK 54+).
* [Android] Native library `tsbackgroundfetch` now hosted on Maven Central.  Custom `maven url` referencing `react-native-background-fetch` in your `android/build.gradle` is no longer required and can be removed.
* [iOS] Native library `TSBackgroundFetch` now hosted on CocoaPods.
* [Changed] Simplified README with links to new [Documentation Site](https://fetch.transistorsoft.com/react-native).

## 4.3.0 &mdash; 2026-01-01
* [iOS] import `TSBackgroundFetch` from Cocoapods

## 4.2.8 &mdash; 2025-05-02
* [Expo][iOS] Add support for swift (`AppDelegate.swift`).

## 4.2.7 &mdash; 2024-12-07
* [Android] Check if RN headless-task is running before calling `headlessJsTaskContext.finshTask(taskId)`
.
## 4.2.6 &mdash; 2024-11-29
* [Android] Implement support for new "Bridgeless Architecture".

## 4.2.5 &mdash; 2024-04-22
* [iOS] Code-sign `TSBackgroundFetch.xcframework` with new Apple Organization (*9224-2932 Quebec Inc*) certificate.

## 4.2.4 &mdash; 2024-03-23
* [iOS] codesign `TSBackgroundFetch`
* [iOS] Add PrivacyInfo -> TSBackgroundFetch.xcframework

## 4.2.3 &mdash; 2024-03-19
* [iOS] Implement new [iOS Privacy Manifest](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files?language=objc)

## 4.2.2 &mdash; 2024-01-29
* [Expo] Fix bug for Expo v50 "Invalid regular expression".
* [iOS] Only allow registration of `BGProcessingTasks` (*Permitted background task scheduler identifiers*) in `Info.plist` which are prefixed with `com.transistorsoft`.  Any other task identifier will be ignored.

## [4.2.1] &mdash; 2023-08-20
* [Android] Detect and dispose of duplicate events.  Android `JobService` has a bug for devices running <= Android M where multiple `backgrou
nd-fetch` events could fire within the same second.

## [4.2.0] &mdash; 2023-07-31
* [Android] Android 14 (SDK 34) support.
* [Android] Android 14 (SDK 34) support:  When using `forceAlarmManager: true`, you must now optionally add the permission `android.permission.USE_EXACT_ALARM` to your `AndroidManifest` to schedule **exact** alarms.  Otherwise `AlarmManager` will use **in-exact** alarms.  **NOTE** You must include the permission **exactly as-shown** with __`android:minSdkVersion="34"`__.

:open_file_folder: `AndroidManifest`
```xml
<manifest>
    <!-- [background-fetch] OPTIONAL:  allows forceAlarmManager: true to use exact alarms -->
    <uses-permission android:name="android.permission.USE_EXACT_ALARM" android:minSdkVersion="34" />
    .
    .
    .
</manifest>
```

## [4.1.10] &mdash; 2023-05-03
* [Android] Gradle v8 now requires `namespace` attribute in gradle files.

## [4.1.9] &mdash; 2023-03-13
* [Android] Fix expo plugin failing on Expo SDK >= 48.  Regular expressions failed because Expo changed lines in the build.gradle files that the Expo plugin was using for anchors for where to inject new src.  Changed to use more fundamental anchor elements for regular expressions that must exist.
* [Android] Fix expo plugin failing on Expo SDK >= 48.  Regular expressions failed because Expo changed lines in the build.gradle files that the Expo plugin was using for anchors for where to inject new src
c

## [4.1.8] &mdash; 2023-01-23
* [Android] Log JobScheduler jobId to facilitate simulating scheduleTask events with `adb shell`:
```bash
// from adb logcat *:S TSBackgroundFetch
TSBackgroundFetch: - registerTask: com.transistorsoft.customtask (jobId: -359368280) <-- 
```
Now copy that `jobId` from logcat and insert into the `adb shell` command to simulate a task:
```bash
$ adb shell cmd jobscheduler run -f com.your.package.name -359368280
```

## [4.1.7] &mdash; 2022-12-15
* Fix typo in previous release.

## [4.1.6] &mdash; 2022-12-15
* `TaskConfig.requiresNetworkConnectivity` was missing from typescript API.

## [4.1.5] &mdash; 2022-10-25
* Remove `peerDependencies`.

## [4.1.4] &mdash; 2022-10-25
* [Expo] The plugin now implements an Expo `ConfigPlugin` for automated Setup.

## [4.1.3] &mdash; 2022-10=11
* [Android] Use `LifecycleManager` for modern headless-detection instead of legacy mechanism requiring permission `GET_TASKS`.

## [4.1.2] &mdash; 2022-07-28
* [Android] Implement gradle ext variable getter `minSdkVersion` instead of hard-coded `16`.

## [4.1.1] &mdash; 2022-06-28
* Fix issue for react-native 0.69:  They made a breaking change with the old, unused react-native.config.js, causing builds to fail.  Simply delete the file `react-native.config.js`.

## [4.1.0] &mdash; 2022-04-06
* [Android] Add new permission required for Android 12: android.permission.SCHEDULE_EXACT_ALARM

## [4.0.5] &mdash; 2022-02-10
* [Fixed][iOS] Remove obsolete `__has_include("RCTEventEmitter.h")` code which was breaking Expo apps.

## [4.0.4] &mdash; 2021-10-22
* [Fixed] EventEmitter warning about `addListener` / `removeListeners`
* [Changed] Re-generate /example app with `react-native init`.  Complete re-factor to use React Hooks.

## [4.0.3] &mdash; 2021-06-30
* [Changed][Android] Allow multiple calls to .configure to allow re-configuring the fetch task.  Existing task will be cancelled and a new periodic fetch task re-scheduled according to new config.
* [Changed][Android] Ignore initial fetch task fired immediately.
* [Changed][Android] `android:exported="false"` on `BootReceiver` to resolve reported security analysis.


## [4.0.2] &mdash; 2021-04-02
* [Fixed] Typescript definition for interface `HeadlessEvent` was missing `timeout: boolean` attribute.  Thanks @mikehardy.

## [4.0.1] &mdash; 2021-02-18

* [Fixed][Android] Fix `java.lang.NullPointerException: Attempt to invoke virtual method 'java.lang.String com.transistorsoft.tsbackgroundfetch.BGTask.getTaskId()' on a null object reference`
* [Fixed][iOS] Mistake implementing timeout callback for TSBackgroundFetch addListener.  Provided old signature.

## [4.0.0] &mdash; 2021-02-12

* [Added][iOS] Implement two new iOS options for `BackgroundFetch.scheduleTask`:
    - `bool requiresNetworkConnectivity`
    - `bool requiresCharging` (previously Android-only).

* [Changed][iOS] Migrate `TSBackgroundFetch.framework` to new `.xcframework` for *MacCatalyst* support with new Apple silcon.

### :warning: Breaking Change:  Requires `cocoapods >= 1.10+`.

*iOS'* new `.xcframework` requires *cocoapods >= 1.10+*:

```bash
$ pod --version
// if < 1.10.0
$ sudo gem install cocoapods
```

* [Added] task-timeout callback.  `BackgroundFetch.configure` now accepts the 3rd callback argument as `onTimeout` callback.  This callback will be executed when the operating system has signalled your background-time is about to expire. You must stop what your task is doing and execute `BackgroundFetch.finish(taskId)` immediately.

```javascript
let status = await BackgroundFetch.configure({  // <-- NEW:  returns Promise
  minimumFetchInterval: 15
}, async (taskId) => {  // <-- task callback.
  console.log("[BackgroundFetch] taskId:", taskId);
  BackgroundFetch.finish(taskId);
}, async (taskId) => {  // <-- NEW:  task-timeout callback.
  // This task has exceeded its allowed running-time.
  // You must stop what you're doing immediately finish(taskId)
  //
  console.log("[BackgroundFetch] TIMEOUT taskId", taskId);
  BackgroundFetch.finish(taskId);
});
```

### :warning: [Android] Breaking Change For Android Headless-task
- Headless task event-object now includes a new attribute `event.timeout` when the OS signals your allowed background-time is about to expire.  You must immediately finish what you're doing and call `BackgroundFetch.finish(taskId)` *immediately*.

```javascript
let myBackgroundFetchHeadlessTask = async (event) => {
  let taskId = event.taskId;
  let isTimeout = event.timeout;  // <-- NEW:  true if this task has timed-out.
  if (isTimeout) {
    // This task has exceeded its allowed running-time.
    // You must stop what you're doing immediately BackgroundFetch.finish(taskId)
    console.log("[BackgroundFetch] Headless TIMEOUT", taskId);
    BackgroundFetch.finish(taskId);
    return;
  }
  console.log("[BackgroundFetch] Headless task:", taskId);
  BackgroundFetch.finish(taskId);
}
BackgroundFetch.registerHeadlessTask(myBackgroundFetchHeadlessTask);
```

* [Changed] API for `BackgroundGeolocation.configure` now returns a `Promise<BackgroundFetchStatus>`

### :warning: Breaking Change:  arguments to `BackgroundFetch.configure`

__OLD__:
When `BackgroundFetch` failed to start (eg: user disabled "Background Fetch" permission in your app settings), the *3rd argument* `failureCallback` would fire with the current `BackgroundFetchStatus`.
```javascript
BackgroundFetch.configure(options, eventCallback, failureCallback);
```

__NEW__:
The current `BackgroundFetchStatus` is now returned as a `Promise` when calling `.configure()`.  The *3rd argument* is now `timeoutCallback`, executed when OS has signalled your allowed background time is about to expire:
```javascript
// BackgroundFetch event handler.
const onEvent = async (taskId) => {  // <-- task callback.
  console.log('[BackgroundFetch] task: ', taskId);
  // Do your background work...
  BackgroundFetch.finish(taskId);
}

// NEW:  Timeout callback is executed when your Task has exceeded its allowed running-time.
// You must stop what you're doing immediately BackgorundFetch.finish(taskId)
const onTimeout = async (taskId) => {
  console.warn('[BackgroundFetch] TIMEOUT task: ', taskId);
  BackgroundFetch.finish(taskId);
}

// Initialize BackgroundFetch only once when component mounts.
let status = await BackgroundFetch.configure({minimumFetchInterval: 15}, onEvent, onTimeout);

console.log('[BackgroundFetch] configure status: ', status);
```

## [3.1.0] &mdash; 2020-06-12
* [Fixed][Android] `com.android.tools.build:gradle:4.0.0` no longer allows "*direct local aar dependencies*".  The Android Setup now requires a custom __`maven url`__ to be added to your app's root __`android/build.gradle`__:

```diff
allprojects {
    repositories {
        mavenLocal()
        maven {
            // All of React Native (JS, Obj-C sources, Android binaries) is installed from npm
            url("$rootDir/../node_modules/react-native/android")
        }
        maven {
            // Android JSC is installed from npm
            url("$rootDir/../node_modules/jsc-android/dist")
        }
+       maven {
+           // react-native-background-fetch
+           url("${project(':react-native-background-fetch').projectDir}/libs")
+       }

    }
}
```

## [3.0.6] &mdash; 2020-05-27
* [Fixed] Android check `wakeLock.isHeld()` before executing `wakeLock.release()`.

## [3.0.5] &mdash; 2020-05-13
* [Fixed] Remove an unnecessary reference to `androidx` to allow the plugin to work with non-androidX for those using RN `<=0.59`.
* [Added] Update *Android Setup* with new required `proguard-rules.pro` for those building release with `minifyEnabled true`.  Fixes #261.

1.  Edit `android/app/proguard-rules.pro`.
2.  Add the following rule:

```bash
# [react-native-background-fetch]
-keep class com.transistorsoft.rnbackgroundfetch.HeadlessTask { *; }
```

## [3.0.4] &mdash; 2020-03-24
* [Fixed] [iOS] Fixed bug calling `start` after executing `stop`.

## [3.0.3] &mdash; 2020-02-21
* [Fixed] [Android] `stopOnTerminate: false` not cancelling scheduled job / Alarm when fired task fired after terminate.

## [3.0.2] &mdash; 2020-02-20
* [Android] Fix Android NPE on `hasTaskId` when launched first time after upgrading to v3

## [3.0.1] &mdash; 2020-02-20

* [iOS] It's no longer necessary to __`registerAppRefreshTask`__ and __`registerBGProcessingTask`__  in `AppDelegate.m` The SDK now reads the App `.plist` and automatically registers those tasks found in  *"Permitted background task scheduler identifiers"*, offering one simple setup method `didFinishLaunching`:  Make the following change to your `AppDelegate.m`:

```diff
#import <TSBackgroundFetch/TSBackgroundFetch.h>

@implementation AppDelegate

(BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
   .
   .
   .
   // [react-native-background-fetch Setup] -- One easy step now:
+  [[TSBackgroundFetch sharedInstance] didFinishLaunching];

-  TSBackgroundFetch *fetch = [TSBackgroundFetch sharedInstance];
-  // [REQUIRED] Register for usual periodic background refresh events here:
-  [fetch registerAppRefreshTask];

-  // [OPTIONAL] IF you've registered custom "Background Processing Task(s)" in your Info.plist above,
-  // for use with #scheduleTask method, register each of those taskId(s) here as well.
-  [fetch registerBGProcessingTask:@"com.foo.customtask"];

   return YES;
}
```


## [3.0.0] &mdash; 2020-02-17
* [Fixed] Android - Incorrect event signature for method stop (not receiving success, failure callbacks)
* [Fixed] iOS - Missing native implementation for method scheduleTask.
* [Changed] Bumped 2.8.0 to 3.0.0 to better flag this version for breaking changes.

* [Added] [Android] New option `forceAlarmManager` for bypassing `JobScheduler` mechanism in favour of `AlarmManager` for more precise scheduling task execution.
* [Changed] Migrate iOS deprecated "background-fetch" API to new [BGTaskScheduler](https://developer.apple.com/documentation/backgroundtasks/bgtaskscheduler?language=objc).  See new required steps in iOS Setup.
* [Added] Added new `BackgroundFetch.scheduleTask` method for scheduling custom "onehot" and periodic tasks in addition to the default fetch-task.

```javascript
BackgroundFetch.configure({
  minimumFetchInterval: 15,
  stopOnTerminate: false
}, (taskId) => {  // <-- [NEW] taskId provided to Callback
  console.log("[BackgroundFetch] taskId: ", taskId);
  switch(taskId) {
    case 'foo':
      // Handle scheduleTask 'foo'
      break;
    default:
      // Handle default fetch event.
      break;
  }
  BackgroundFetch.finish(taskId);  // <-- [NEW] Provided taskId to #finish method.
});

// This event will end up in Callback provided to #configure above.
BackgroundFetch.scheduleTask({
  taskId: 'foo',  //<-- required
  delay: 60000,
  periodic: false
});
```

## Breaking Changes
* With the introduction of ability to execute custom tasks via `#scheduleTask`, all tasks are executed in the Callback provided to `#configure`.  As a result, this Callback is now provided an argument `String taskId`.  This `taskId` must now be provided to the `#finish` method, so that the SDK knows *which* task is being `#finish`ed.

```javascript
BackgroundFetch.configure({
  minimumFetchInterval: 15,
  stopOnTerminate: false
), (taskId) => {  // <-- [NEW] taskId provided to Callback
  console.log("[BackgroundFetch] taskId: ", taskId);
  BackgroundFetch.finish(taskId);  // <-- [NEW] Provided taskId to #finish method.
});
```

And with the Headless Task, as well:
```javascript
let backgroundFetchHeadlessTask = async (event) => {  // <-- 1.  Headless task receives {}
  // Get taskId from event {}:
  let taskId = event.taskId;
  console.log("[BackgroundFetch] Headless event received: ", taskId);

  BackgroundFetch.finish(taskId);  // <-- 2.  #finish with taskId here as well.
}

BackgroundFetch.registerHeadlessTask(backgroundFetchHeadlessTask);

```

## [2.7.1] &mdash; 2019-10-06
- [Fixed] Resolve StrictMode violations; typically from accessing SharedPreferences on main-thread.

## [2.7.0] &mdash; 2019-08-16
- [Added] Auto-linking support for `react-native >= 0.60`.  See the *Auto-linking* setup in the README for more information.

:warning: If you have a previous version of **`react-native-background-fetch < 2.7.0`** installed into **`react-native >= 0.60`**, you should first `unlink` your previous version as `react-native link` is no longer required.

```bash
$ react-native unlink react-native-background-fetch
```

## [2.6.1] &mdash; 2019-07-04
- [Added] New `react-native.config.js` wanted by `react-native > 0.60.0`.  https://github.com/react-native-community/cli/blob/master/docs/dependencies.md

## [2.6.0] &mdash; 2019-05-30
- [Added] Added extra Android `JobInfo` constraints `requiredNetworkType`, `requiresCharing`, `requiresBatteryNotLow`, `requiresStorageNotLow`, `requiresDeviceIdle`.
- [Fixed] Merge PR [transistor-background-fetch](https://github.com/transistorsoft/transistor-background-fetch/pull/4)
- [Fixed] Merge PR [transistor-background-fetch](https://github.com/transistorsoft/transistor-background-fetch/pull/2)

## [2.5.6] &mdash; 2019-05-09
- [Fixed] Monkey patch xcode npm module to ignore case in `findPBXGroupKeyAndType`.  Some projects physical folder name might be "foo" but the XCode group-name might be "Foo".

## [2.5.5] &mdash; 2019-05-09
- [Fixed] react-native link script failed for Expo apps.  Failed to find projectGroup by name.  Finds it by path or name now.

## [2.5.4] &mdash; 2019-04-18
- [Fixed] Windows issue in new react-native link script for Android

## [2.5.3] &mdash; 2019-04-15
- [Added] Added android implementation for `react-native link` script to automatically add the required `maven url`.  No more extras steps required &mdash; simply:  `react-native link react-native-background-fetch`.

## [2.5.2] &mdash; 2019-04-10
- [Fixed] Fixed `react-native link` scripts to detect when installing into an app already configured for Cocoapods.

## [2.5.1] &mdash; 2019-02-27
- [Changed] Remove unnecessary gradle directive `buildToolsVersion`.

## [2.5.0] &mdash; 2019-02-07
- [Changed] Use updated gradle method `implementation` instead of deprecated `compile`.

## [2.4.6] &mdash; 2019-01-11
- [Added] Android:  Double check that app isn't in foreground before executing headless task (thanks to @macgregorT).

## [2.4.5] &mdash; 2018-11-28
- [Fixed] Wrap Android HeadlessTask executor in try/catch to swallow errors if run while app is in foreground.

## [2.4.4] &mdash; 2018-10-29
- [Fixed] react-native link scripts for Windows (PR #114)
- [Added] Typescript definitions.

## [2.4.3] &mdash; 2018-05-23
- [Fixed] Fix link error when iOS and npm project name are diferent
- [Fixed] Clear event-listeners when `#configure` is called.  When used with `react-native-background-geolocation` in "Headless Mode", this plugin could accumulate event-listeners with each reboot after terminate.
- [Added] Add convenience method `BackgroundGeolocation#registerHeadlessTask`, to be used instead of `AppRegistry#registerHeadlessTask`.

## [2.4.2] &mdash; 2018-05-07
- [Added] Implement ability to provide `UIBackgroundFetchResult` to `#finish` rather than hard-coded `UIBackgroundFetchResultNewData`

## [2.4.1] &mdash; 2018-03-18
- [Fixed] react-native link was broken for iOS due to unused aggregate target.  Remove unused targets.

## [2.4.0] &mdash; 2018-02-27
- [Changed] The Android library `tsbackgroundfetch.aar` has be composed as a *Maven* repository.  The installation procedure has changed slightly now and `flatDirs` has been replaced with a `maven url`.  See the corresponding installation docs for more information.
- [Changed] Android will check for *application-wide configuration properties* `buildSdkVersion`, `buildToolsVersion`, `targetSdkVersion`.  See the Wiki "Solving Android Gradle Conflicts" for more information.

## [2.3.0] &mdash; 2018-01-22
- [Added] Android implementation using `JobScheduler` / `AlarmManager`

