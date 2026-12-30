# CHANGELOG

## 4.10.1 &mdash; 2026-12-30
- fix(WO-219): the app no longer hangs when Motion & Fitness permission isn't granted (react-native-background-geolocation #2694). The SDK then detects motion from the accelerometer, as it does on every device with `disableMotionActivityUpdates: true`, and three of its steps waited for the queue that reads the accelerometer. Starting motion detection waited on the main thread when the permission answer arrived, at launch and each time tracking starts. Each classification of the accelerometer, every `activityRecognitionInterval` (10 seconds by default), held up every new location on the main thread while it waited. And the location the SDK takes to check whether the device has started or stopped moving waited on the main thread for its own classification. When that queue was slow the main thread hung: 3 to 7 seconds in the field, long enough at launch for iOS's watchdog to terminate the app. Nothing waits for the queue now. Each classification is applied when it is ready, and dropped if motion detection stopped or restarted in the meantime. On the accelerometer, the check on that location now uses the classification from the last interval, up to 10 seconds old by default, as it already did with Motion & Fitness; the location's speed is used from the next interval. With Motion & Fitness granted and `disableMotionActivityUpdates` off, the SDK doesn't use the accelerometer and was not affected
- fix(WO-231): changing `geolocation.filter.rollingWindow` while the SDK is tracking now keeps the newest locations in the filter's window. The SDK judges each location against a window of recent ones. Their average distance sets how far a location may jump before the filter caps it or rejects it as an outlier. The steadiness of their speeds is one of the signals for whether the device is stationary, which the odometer uses. A change of `rollingWindow`, through `setConfig()`, or through `ready()` or `reset()` while tracking, kept older locations instead of the newest. A larger window also counted distances from before the change. Both lasted until the window had refilled. Separately, on a trip after a stop, once the window had filled again, its average speed was off by a speed left from the previous trip, which made the device look less steady than it was until the next stop. Also, a change to a `geolocation.filter` setting no longer changes the window while a location is being evaluated.
- fix(WO-238): with `preventSuspend`, tracking now starts about `stationaryRadius` (25 m by default) beyond the accuracy of the location, as it did before 4.0, where since 4.0 it started at about 150 m or more (flutter_background_geolocation #1736). While the device is stationary and iOS reports a moving activity, the SDK takes a location to check whether the device has moved. It compared that location with the stationary geofence, at least 150 m, instead of `stationaryRadius`, so most departures waited for the geofence to exit. The log line `Location still within stationaryRadius (25 m)` printed the setting, not the distance it tested
- fix(WO-238): while stationary, a moving activity at medium confidence (which the SDK reports as 66, below the default `minimumActivityRecognitionConfidence` of 70) no longer cancels a check already scheduled by a high-confidence one. Each heartbeat while iOS reports a moving activity also schedules the check again, as before 4.0, so a check that failed to get a location is retried.
- fix(WO-184): while the device is stationary, the SDK now keeps checking whether it has started moving as long as iOS reports a moving activity. When iOS reports one, the SDK checks again every `activityRecognitionInterval` (10 seconds by default) plus 1 second, taking a location when the check calls for one. When a check found it was too early to take a location, for example because it had taken one less than 20 seconds before, the SDK meant to check again after that interval, but that next check was cancelled as soon as it was scheduled. Nothing then checked until iOS reported a different activity, or until the device left the stationary geofence (at least 150 m away), so tracking could start minutes late (flutter_background_geolocation #1736)

## 4.10.0 &mdash; 2026-12-10
- fix: `getCurrentPosition()` no longer returns at once with an old location that iOS delivers as a new one (react-native-background-geolocation #2683). When location updates start, iOS first delivers the last location it has, often many seconds old. The SDK counted it as one of the request's `samples`, so with `samples: 1` the request returned that location within milliseconds, before a new one could arrive. A location taken before a request started is no longer one of its samples: unless it already meets the request's `desiredAccuracy` and `maximumAge`, the request waits for new locations, and returns the old one only if none arrives before its `timeout`. On the Simulator, a fixed location sends no new locations, so a `getCurrentPosition()` with the default `maximumAge` of `0` now waits out its whole `timeout` before it returns: pass a `maximumAge`, or play a route such as City Run. The same holds for the location the SDK fetches itself for a `motionchange`, a geofence `ENTER` or `EXIT`, and `setOdometer()`. Each new location now also reaches the request. It was given the most accurate location so far instead, so after a precise old location the fresher ones that met the request's `desiredAccuracy` and `maximumAge` never reached it; a `watchPosition()` running at the same time was given that one location again with every update, and `onLocation` received it as a `sample` each time. With `allowStale: false` (`TSCurrentPositionRequest.allowStale`, and `getCurrentPosition(allowStale:)` in the Swift API), `maximumAge` is now a limit on a location taken before the call: the call returns none older than `maximumAge` when it returns, and a location taken during the call at any age. With no location it may return by the `timeout`, the call fails with a timeout error (408). Before, it accepted a location up to five times `maximumAge` old, or 30 seconds old if that is longer, whenever it was taken, and could fail with 404 (WO-224)
- fix: when iOS reports an error other than a denied permission (for example `kCLErrorLocationUnknown`, which iOS reports when it can't get a location right away, and keeps trying) and no location follows within 5 seconds, `getCurrentPosition()` now ends with the location it would return at its `timeout`: the best of the new locations it received, or else an old one, as `allowStale` permits. Only with no location to return does it fail with iOS's error. It failed with iOS's error before, even when it had received some of its `samples`. The same holds for the location the SDK fetches itself for a `motionchange`, a geofence `ENTER` or `EXIT`, and `setOdometer()`; a geofence `DWELL` still fails with iOS's error (WO-224)
- fix: an iOS error such as `kCLErrorLocationUnknown` that arrives before a `getCurrentPosition()` call is made no longer ends that call early. Within 5 seconds of such an error, a call could fail with it less than a second after it was made, whether or not another location request was running when the error arrived, including the SDK's own for a `motionchange`. An error during the call still ends it as above. And a second such error within 5 seconds of the first no longer leaves a call waiting out its whole `timeout` to fail with a timeout error (WO-224)
- fix: while the device is stationary, the SDK takes a location to check whether it has started moving, for example when iOS reports a moving activity or on a background fetch. That check's failures no longer reach the `onLocation` error callback. They are the SDK's own: a failed check is only skipped. The check also refuses a location taken before it that is more than 3 seconds old now, so it fails more often than before (WO-224)

## 4.9.3 &mdash; 2026-12-08
- fix(WO-218): the app no longer hangs while the SDK stops monitoring geofences (react-native-background-geolocation #2666). Stopping the geofence manager read the app's monitored regions on the thread that called `stop()`, and stopping one geofence read them on the main thread whatever the caller. That read waits on a reply from iOS's location service, which takes up to 16 seconds at launch. It ran on the main thread in `ready()`'s own `stop()` on a background launch with `stopOnTerminate: true` (or after a reboot with `startOnBoot: false`) when a geofence event had already started the geofence manager; in every `stop()` and `removeGeofences()` from the Flutter and Cordova plugins, which call them on the main thread; and, from every plugin, in `removeGeofences()` with identifiers and when a geofence event arrives while tracking is stopped. The regions are now read off the main thread and stopped on it, and a single geofence is stopped by its identifier with no read at all. `stop()` now returns before iOS's regions are stopped; `removeGeofences()` still answers after. A geofence manager started again before the stops run keeps its geofences, and when the app terminates the geofences are still stopped before it exits
- fix(WO-218): the app no longer hangs while the SDK works out which geofences iOS should monitor (react-native-background-geolocation #2666). After each location it evaluates, and 0.2 seconds after `addGeofences()` or `removeGeofences()`, the SDK read the app's monitored regions on the main thread, and `addGeofences()` read them on the thread that called it, the main thread in a native app. That read waits on a reply from iOS's location service, which takes up to 16 seconds at launch. The regions are now read off the main thread; the geofences are started and stopped on it once the read returns. Locations that arrive during a slow read are evaluated together when it returns, each one still checked against polygon geofences, oldest first. `addGeofences()` still answers after a re-added geofence's old region is stopped, but now before the new geofences are registered with iOS: the `geofenceschange` event that reports them comes after the answer, where it came before it
- fix(WO-220): in geofences-only mode (`startGeofences()`) with 18 or fewer geofences, the SDK no longer takes locations between your geofences (react-native-background-geolocation #2680). With that few, every geofence is registered with iOS and the SDK discards any other location, but it still took them. Each `motionchange` (in this mode, at `startGeofences()` and whenever the app is opened) turned on significant-location changes, which kept waking the app along every route until `stop()`, and each background fetch requested a location. iOS shows those locations on the map in its prompt asking whether to keep allowing "Always" access. In this mode the SDK now starts no significant-location changes and monitors no stationary region, stops the ones an earlier version left running (the significant-location changes when the SDK starts, the stationary region the next time the app is opened), and requests no location on a background fetch unless one of your geofences is a polygon. With exactly 18 geofences the SDK also behaved as though it had more than iOS can monitor at once, and requested locations in the background; it now does that only from 19, when it monitors the nearest geofences and swaps them as the device moves. Geofence events are unchanged, including the relaunch of a terminated app. Work that ran on those wakes (an upload retry, a headless task, a `DWELL` timer) now runs on geofence events, background fetches, and when the app is opened
- fix(WO-221): an app that first uses the SDK off the main thread now receives locations. When the first call into the SDK (`BGGeo.shared` in the Swift API, or `[TSLocationManager sharedInstance]`) came from a background thread, for example in a `Task.detached` or on a background queue, the SDK created the location manager that serves `motionchange`, `getCurrentPosition()` and `watchPosition()` on that thread. iOS delivers a location manager's locations on the thread that created it, which never received them, so until the app was terminated every `motionchange` failed with a timeout (408), `getCurrentPosition()` timed out or returned an old location, every geofence `ENTER` and `EXIT` event was dropped after 30 seconds waiting for its location, and `watchPosition()`, polygon geofences and the odometer got no location from it either. That location manager is now created on the main thread, whichever thread first uses the SDK. The React Native, Flutter, Capacitor and Cordova plugins first use the SDK on the main thread and were not affected

## 4.9.2 &mdash; 2026-12-04
- fix(WO-210): locations no longer stop in the middle of a drive because iOS couldn't tell for a moment what the device was doing (react-native-background-geolocation #2691). iOS then delivers a motion-activity sample that names no activity. Since 4.0 the SDK took a high-confidence one for "not moving" and began stop-detection, which discards every location, often for the whole `stopTimeout`. The SDK ignores these samples again, as 3.x did, so they no longer fire `activitychange` with `unknown`
- fix(WO-210): a moving activity now ends stop-detection at medium confidence. Since 4.0 it had to reach `minimumActivityRecognitionConfidence` (default 70), and the SDK reports iOS's medium confidence as 66, so only a high-confidence `in_vehicle` could end it. The setting still applies to an activity that could begin a stop
- fix(WO-210): with a `stopDetectionDelay` under 1000 ms (the default is 0), stop-detection now begins one `activityRecognitionInterval` (10 seconds by default) after the device is first detected as not moving, and only if it is still not moving. Since 4.0 a delay of 0 began it at once; 3.x waited, as the SDK does again. A longer delay also checks that the device is still not moving when it ends
- fix(WO-210): `stopDetectionDelay` has been in milliseconds since 4.0, and was in minutes before. An app that upgrades straight from 3.x now has its saved value converted. A value from 1 to 999 logs a warning and is not changed, whether it comes from your app or was saved by an earlier 4.x. The log and `TSActivityConfig.h` now say milliseconds, where they said minutes and seconds

## 4.9.1 &mdash; 2026-11-25
- fix: in the Swift API, ignoring the `EventSubscription` an `on*` method returns is now a compiler warning (`result of call to 'onHttp' is unused`). Releasing a subscription removes its listener, so `bgGeo.onHttp { … }` with the result ignored registered the listener and removed it on the same line, and the listener never fired. Keep the subscription for as long as you want events, e.g. in a property of a long-lived object: `.store(in: &subscriptions)` (WO-199)
- feat: `EventSubscription.cancel()` removes the listener without waiting for the subscription to be released. Calling it again, or releasing the subscription afterwards, does nothing more (WO-199)

## 4.9.0 &mdash; 2026-11-18
- fix: the SDK now requires TSBackgroundFetch 4.2.1 or any later 4.x, was 4.1.x, on CocoaPods (`>= 4.2.1`, `< 5.0`) and Swift Package Manager (`from: "4.2.1"`). The latest background-fetch plugins require TSBackgroundFetch 4.2, so an app that used one of them with a Background Geolocation plugin could not resolve its packages. TSBackgroundFetch 4.2 requires iOS 15, as the SDK now does. With CocoaPods, run `pod update TSLocationManager TSBackgroundFetch`: `pod install` alone keeps the versions in `Podfile.lock` (WO-193)
- fix: the framework builds with Xcode 27 again. Xcode 27 refuses any deployment target below iOS 15.0 (an
  error, where Xcode 26 warned), so the minimum iOS is now 15.0, was 13.0: the Xcode project, the podspec and
  Package.swift all say so. iOS 15 runs on every device iOS 13 did.
- fix: the app no longer hangs at launch while the SDK releases the location monitoring an earlier run of the app left registered with iOS (4.7.2, WO-104). The SDK read the app's monitored regions on the main thread to find a leftover stationary region and leftover geofences: in `ready()` with tracking off; in `stop()`, which `ready()` calls on every background launch with `stopOnTerminate: true` (the default) and after a reboot with `startOnBoot: false`; and in `changePace(true)`. That read waits on a reply from iOS's location service, which takes up to 16 seconds at launch: long enough for iOS's watchdog to terminate the app. The regions are now read off the main thread and stopped on it. Before it stops a leftover, the SDK checks again that nothing started in the meantime has taken it over: a stationary region that tracking has armed since, or geofences that `startGeofences()` kept. When the app terminates, leftovers are still released before it exits. `stop()` and `removeGeofences()` called off the main thread (React Native calls them on its module queue) no longer read the geofences on the main thread either. Reported in react-native #2666

## 4.8.3 &mdash; 2026-10-27
- fix(WO-188): the SDK's two alerts now show in an app built on a UIScene template. One reports a location or geofence template that fails to render (with `logger.debug` on); the other, a device the demo server (tracker.transistorsoft.com) has banned. Both were presented on the view controller the plugin found at startup, which it looks for on the app delegate's window. In a scene app that window belongs to the scene, so the plugin can find none (the Capacitor plugin finds none on Capacitor 8.5's template, nor the Flutter plugin on Flutter 3.47's), and the alert was dropped without a word; the error was still logged. When no view controller was found, the alert is now presented on the foreground scene's top view controller, as the location-permission alert already is. An app that never sets `viewController` (the native SDK used directly) now sees these alerts too

## 4.8.2 &mdash; 2026-10-23
- fix(WO-185): with `preventSuspend`, a stationary app in the background no longer stops renewing its background time. When it stopped, iOS suspended the app about 30 seconds after it went to the background, and no heartbeat fired until the device moved or the app was opened (react-native-background-geolocation #2674). Two things stopped the renewal: a reading of unlimited background time while in the background, which iOS can report for a moment after the app enters the background (also when the app returned to the background within 3 seconds of leaving it) and which the SDK took to mean no renewal was needed; and a stationary `motionchange` completing while the heartbeat ran, which released the heartbeat's background task along with the stop-detection one, and nothing created it again

## 4.8.1 &mdash; 2026-10-15
- feat(WO-166): the odometer now integrates filtered positions. Every fix the tracking filter accepts goes through a position filter whose gain follows the fix's own speed, and the odometer books the distance between the positions it last booked to, so a fix refused at the odometer's accuracy gate no longer loses its step (iOS used to measure the next step from the refused fix: 260 m lost on one ordinary drive), and a gap or a process restart is caught up as a chord; a parked device no longer adds wander while the OS reports it stationary, also when its fixes come seconds apart; without a reported speed it adds little when the reported accuracy is coarse, more when it is fine, and short back-and-forth movement within a few tens of metres is not counted (a device whose OS reports motion while parked still adds distance); `kalmanProfile` now selects the smoothing (`Aggressive` follows the fixes most, `Conservative` smooths most and cuts the most corners, `Default` sits between; at riding and driving speed the three agree; they differ at walking pace, between about 1 and 3 m/s, mostly at `distanceFilter: 0`; below about 1 m/s the stationary detection decides and the three read the same; at the default `distanceFilter` the difference is a fraction of a percent); `odometerUseKalmanFilter: false` integrates the fixes themselves with the same gates, holds and gaps (neither setting reproduces the odometer of earlier versions, and no setting does). The odometer measures its time on a clock that keeps counting through sleep, so a change of the device's wall clock no longer costs it distance. `stop()` now keeps the odometer total and forgets only its reference, as Android does and as `Location.odometer`'s documentation says; it used to zero the total in memory and, with `stopOnTerminate`, persist the zero. At a stop, the distance still held is booked when the device next moves, not at the motionchange event, so per-trip differences between motionchange records shift accordingly; a trip ended by `stop()` or `setOdometer` loses the distance still held at that moment (0 to 24 m at the ends of our recordings). Odometer values move on upgrade: on our recordings −0.6 to +1.7 % per trip at `distanceFilter: 0`. `odometer_error` becomes an uncertainty index that stays small on straight roads, grows where the path turns and across gaps, with no confidence level: 5 to 15 times smaller than before, after the next `setOdometer`/`resetOdometer` (an upgraded install continues from its stored value until then). If you bill on odometer values, compare a release build against your current one before shipping. Both platforms compute the same odometer from the same fixes: one specification, one shared expected file both suites reproduce
- feat(WO-170): Swift `BGGeo.shared.deviceSettings.isPowerSaveMode`. `DeviceSettings` was declared and nothing handed an instance over, so the Swift API had no way to read it
- feat(WO-171): Swift `HeartbeatEvent.locationEvent`, the heartbeat's location as a typed `LocationEvent` (uuid, `isMoving`, odometer, battery, activity, age), as Kotlin's heartbeat carries it. `location` stays the raw `CLLocation`; those fields could be read only from `data`, untyped
- feat(WO-160): Swift `BGGeo.Sensors` has a `platform` member, `"ios"`, as `getSensors()` reports it in every plugin. The Swift API had no way to read it
- feat(WO-167): Swift `activity.triggerActivities` is now a `[BGGeo.TriggerActivity]` (`[.inVehicle]`), where it was a comma-separated `String`, as the plugins take an array. Code that assigns a string no longer compiles: use the array, or `triggerActivitiesString`, which keeps the string form and is deprecated. What the SDK stores is unchanged
- feat(WO-168): Swift `BGGeo.shared.deviceInfo` reports the device as `getDeviceInfo()` does in every plugin: `model`, `manufacturer`, `version`, `platform` (`"iOS"`) and `framework` (`"swift"`). The Swift API had no way to read it
- fix(WO-173): a polygon geofence no longer loses its ENTER for the rest of a visit when the device comes to rest before the ENTER is confirmed (flutter_background_geolocation #1719). Since 4.5.0 the SDK pauses a polygon's location updates once the device has held station for about 21 minutes, because iOS never pauses them itself. The pause did not check whether the polygon's ENTER had fired, and once paused the polygon tested no location at all until the SDK saw the device move tens of metres (often 100 m or more indoors). So a device that came to rest inside the polygon's containing circle before three of its locations had landed inside the polygon (parked just outside it, or inside with locations too inaccurate to count) got no ENTER until it left the circle and came back. While its ENTER is unconfirmed, a paused polygon now tests every location the SDK obtains anyway (the background-fetch location check, `getCurrentPosition()`, a significant-change location), as it did before 4.5.0, and a new ENTER of its containing region restarts its location updates. The pause itself is unchanged. Also fixed in the same detector:
  - It no longer carries its clock from a polygon that has gone into the next one, which paused the new polygon on its first location.
  - It no longer pauses on a location that shows the device has moved.
  - A polygon engaged while another polygon's updates are paused now starts location updates. It used to wait for some other location request.
  - A polygon now counts each location once and in order: a location that repeats or predates the last one tested no longer counts as another hit.
  - In geofences-only mode the SDK no longer stays in the moving state after a background launch. `isMoving: true` passed to `ready()` is applied at every launch, and in a process iOS launched in the background it left the SDK "moving", so the SDK skipped its periodic background-fetch location check. Geofences-only mode is now always stationary, as the SDK already treated it in the foreground (WO-173)
- fix(WO-055): an empty list of identifiers now removes no geofence where the caller names the list: Swift `geofences.removeAll([])` and the RPC command `["removeGeofences", []]` succeed and touch nothing. They used to remove every geofence, so a call that named no identifier, for example a list filtered down to nothing, deleted them all. "All" is the absence of a list: Swift `geofences.removeAll()` and the RPC command `["removeGeofences"]`; a server that sends `["removeGeofences", []]` to remove every geofence must drop the argument. Objective-C `-removeGeofences:success:failure:` is unchanged: `nil` or an empty array removes every geofence, because every released plugin calls it with an empty array to remove all. Its parameter is now declared `nullable`
- fix(WO-103): a geofence `DWELL` no longer crashes the app when iOS delivers no location during the geofence's `loiteringDelay`. The SDK keeps location updates on for that time and reports the `DWELL` with the best location it received. When it received none, it built the event from no location and the app crashed with `NSInvalidArgumentException`. The `DWELL` is now reported with the last location iOS holds for the device, which may be older than the `loiteringDelay`, and a warning in the SDK's log says so. The SDK uses that location for the `DWELL` only: it does not take it for the device's current position, and does not re-evaluate which geofences are nearby from it. When iOS holds no location, or only one it marks as invalid, the `DWELL` is not reported and the log has a warning, as on Android, which drops a geofence event that arrives without a location. As before, a `DWELL` is also not reported when iOS reports a location error and then delivers no location for 5 seconds (WO-103)
- fix(logger): `uploadLog` now sends your configured `http.headers` and the `authorization` token, as location sync does. The upload request carried neither, so an endpoint that requires authentication refused it (react-native-background-geolocation #2660). A `Content-Type` or `Content-Length` in `http.headers` is not applied: the multipart upload sets its own. An expired `authorization` token is not refreshed for the upload: only a location sync refreshes it. `uploadLog` also no longer follows an HTTP redirect, as on Android: a 3xx response is now a failure. A 301, 302 or 303 re-sent the upload as a GET without the log, so an upload redirected to a login page that answered 200 succeeded although the server never received the log. A 307 or 308 re-sent the log and the upload succeeded; it now fails, so give `uploadLog` the final URL. The Remote Control (RPC) `uploadLog` command sends the same request. Some pre-signed storage URLs refuse a request that also carries an `Authorization` header: an upload to one now fails when `http.headers` or `authorization` sets one
- fix(http): location sync no longer follows a 301, 302 or 303 redirect. iOS re-sent the request to the redirect's `Location` as a GET without the locations, and when that page answered 200 (a login page, for example, when a server that authenticates by session redirects a request it does not recognise), the SDK took the 200 for the server's receipt and deleted locations the server never received. Such a redirect is now a failed sync, as on Android: the locations stay in the database and are sent at the next sync, and the `http` event reports the redirect's status. A 307 or 308, which re-sends the same request, is still followed, but now, as on Android, only to the same host and never from https to http, since the redirected request carries your `http.headers`; one to another host, or from https to http, is a failed sync. iOS does not send the `Authorization` header with a redirected request, so a redirected sync that the server authenticates by that header is refused there, and the locations are kept. Your server must answer the sync itself with 200, 201 or 204: one that stores the locations and then redirects (Post/Redirect/Get) now receives the same locations again at every sync, and the locations queued behind them are not sent

## 4.8.0 &mdash; 2026-10-09
- feat(WO-134): the configuration the SDK stores on the device is now encrypted. `http.headers`, `http.params`, `persistence.extras`, the `authorization` tokens and the rest of the config were stored as plain text in the app's `NSUserDefaults`. They are now stored encrypted (AES-256-GCM) under a key held in the Keychain, readable after the first unlock following a reboot, as the config always was, and kept to this device, so it is not included in a backup; only the SDK's runtime state (`enabled`, `isMoving`, `trackingMode` and the like) stays in plain text. A config stored by an earlier version is read as before and stored encrypted the first time the app runs on this version; if the Keychain cannot be read at that moment, the stored config is left as it is and converted at a later launch. When the stored config cannot be decrypted (a Keychain error, a key deleted by the app, or a backup restored onto another device, since the key is not in the backup), nothing stored is touched: the SDK starts stopped, on the default config, and reports `isFirstBoot: true`, so `ready()` applies the config it is given, whatever `reset` says, and the SDK then resumes from the stored `enabled`. After a restore onto a new device, tracking therefore resumes at the app's first `ready()`, as before; config the app had set later with `setConfig` has to be set again. Until `ready()` is called, nothing is recorded, nothing stored is overwritten, and the SDK stops none of its region monitoring. An app that deletes its own generic-password Keychain items (on logout, say) deletes the SDK's key with them; the SDK stores the key again the next time the config changes, and if the app is terminated before that, the next launch is one whose stored config cannot be decrypted, as above. An earlier version of the SDK cannot read the encrypted config: after a downgrade, tracking stops until the app is opened, and an app that calls `ready()` with `reset: false` must run once with `reset: true`. Values placed in `persistence.extras` are still copied into every recorded location in the SDK's SQLite database, which is not encrypted (capacitor #406)
- fix(WO-134): the values of `http.headers` are now masked in the SDK's log, as they already were on Android. With `logger.logLevel` at debug or above (the default is off) the SDK logs its config at launch; the `authorization` tokens were masked there and the header values were not, so an `Authorization` header or an API key ended up in a log that may be emailed or attached to a support request. The header names are still shown, and so are the first five characters of a longer value. The debug line logged after a token refresh no longer includes the server's response, which carried the new access and refresh tokens

## 4.7.3 &mdash; 2026-10-08
- feat(WO-135): a server can now make a device delete its queued locations. `"destroyLocations"` is a new command for the response RPC (the `"background_geolocation"` key of an HTTP response body) and does what `destroyLocations()` does. Commands run in the order returned, each starting when the one before it has ended, so `[["stop"], ["destroyLocations"]]` stops tracking and then empties the queue. The pair is ordered, not transactional: a batch that is already being uploaded when the commands arrive is still sent. Send it only to devices on this version or later: an earlier version does not know the command and runs no further RPC command until the app is restarted (capacitor #406)
- fix(WO-137): the RPC commands in a `401` response are now run. iOS sent every `401` to its token refresh and read the response for commands only when that refresh succeeded and the retried upload was refused with a second `401`. With a refresh that failed, or with no `authorization.refreshUrl` at all, the commands never ran, so a server could not stop a device, or delete its queued locations, with the `401` it answers a revoked device. Each `401` is now read once, when it arrives, as on Android and as documented. A server that already returns commands in a `401` will see them run on iOS from this version
- fix(WO-136): an RPC command no longer stops every RPC command after it. The SDK starts each command of a response when the one before it reports that it has ended, and several never reported it: a command the SDK does not know, `setOdometer` and `resetOdometer`, and `setConfig`, `changePace`, `addGeofence`, `addGeofences`, `removeGeofence`, `removeGeofences` or `uploadLog` given an argument that is missing or of the wrong type. Every later command, in that response and in every later one, was queued and not run until the app's process ended. Each now reports it. `setOdometer` and `resetOdometer` report it when their position request ends, so the command after them waits for that. `destroyLog`, documented as a supported command, was one the SDK did not know: it now deletes the log. A `setOdometer` whose argument is neither a number nor a string crashed the app; it is now logged and skipped
- fix(WO-136): a malformed RPC command can no longer crash the app. What a response held under `"background_geolocation"` was used as it came, and a value of the wrong type raised an exception that ended the app: a command name that is not a string, a list element that is not a command, an `addGeofence` or `addGeofences` with `null`, a list or an object where a number, a boolean or the `extras` object belongs, and a `removeGeofences` with a number that names an existing geofence. Each is now logged and skipped. A geofence with a field of the wrong type, or without an `identifier`, is refused, as on Android; `removeGeofences` reads a number as the identifier it spells; and an exception raised by a command is logged and the next command runs. `addGeofence` also told its caller nothing when the one geofence could not be stored, for example a polygon with a single vertex: the RPC queue stopped there, and an app's `addGeofence` never completed. Its failure callback is now called

## 4.7.2 &mdash; 2026-10-05
- fix(WO-107): creating a polygon geofence no longer writes two `NSLog` lines. The SDK logged each polygon's enclosing circle, whatever `logger.logLevel` said, and NSLog is synchronous: with thousands of polygons, part of the time `addGeofences` took (RN #2668)
- fix(WO-104): `stop()` now releases the location monitoring that an earlier run of the app left registered with iOS, which kept waking a stopped app. iOS keeps region, significant-location-change and visit monitoring registered after the app's process ends, and with `stopOnTerminate: false` terminating the app mid-tracking deliberately leaves the stationary region and significant-change monitoring registered so that iOS relaunches it. `stop()` released only what the current process had started, so in a relaunched app it left them in place: the stationary region kept relaunching the stopped app in the background until it fired, and leftover significant-change monitoring was never released at all. Leftover geofences stayed monitored too, and a geofence event that arrived while tracking was stopped was still delivered; it is now dropped and that geofence is no longer monitored. A `stop()` made before the SDK's own start after `ready()` (React Native and Cordova resolve `ready()` about 0.75 s earlier), or after a background relaunch had resumed tracking ahead of `ready()`, released nothing at all, and left location updates running in the second case. An app relaunched while moving now removes the old stationary region as soon as tracking resumes: left registered, it fired later as a stationary exit on a device already moving, giving a duplicate `motionchange` event or, with `triggerActivities` set, "Motion trigger denied" and tracking forced into the stationary state. A launch with tracking off releases what an earlier version left behind. Significant-change and visit monitoring are released only when the SDK registered them, so monitoring that the app itself or another SDK started is left alone; the one exception is the first launch after upgrading from an earlier version, which cannot tell. While the scheduler is enabled, `stop()` leaves significant-change monitoring to it, since a significant-change wake is how a stop-period re-evaluates the schedule. Reported in react-native #2666 (WO-104)
- fix(ios): `preventSuspend` no longer stops a few minutes into the background. The SDK renews its background time with a timer that fired with 5 s of that time left, which is when iOS calls a background task's expiration handler (measured on iOS 26). When the handler ran first, the log showed `FORCE KILL BACKGROUND TASK`: the handler ended the SDK's prevent-suspend task and stopped the timer, and nothing restarted them while the device stayed stationary. iOS then suspended the app, and `onHeartbeat` stopped until the app was next opened. The timer now fires with 10 s left, as it did in TSLocationManager 3.x, the 4.x plugins (cordova #2439)
- fix(WO-079): `persistence.maxRecordsToPersist`, `persistence.maxDaysToPersist` or `persistence.persistMode` set to a string that is not a whole number, e.g. `"c4"` or `"10m"`, now takes the setting's default, as on Android. iOS read such a string as `0`: `maxRecordsToPersist` 0 **deleted every stored location**, `maxDaysToPersist` 0 purged every record, and `persistMode` 0 is `None`, so the SDK silently stopped persisting. The defaults are `-1` (no limit), `1` day and `All`. A string holding a whole number, e.g. `"5000"`, still works. The typed APIs cannot send such a value; a JavaScript app can, for example from a text field or a remote configuration (long-standing)

## 4.7.1 &mdash; 2026-09-27
- docs(swift): the `BGGeo.ready(transistorAuthorizationToken:)` example now compiles. It calls `BGGeo.TransistorAuthorizationService.findOrCreateToken` by its full name and passes the `url` it requires, `https://tracker.transistorsoft.com`
- fix(WO-066): a `setConfig` whose only change was `authorization.accessToken` or `authorization.refreshToken` is now saved at once. The SDK compared the old and new configuration with both tokens masked down to their first five characters, which every JWT shares (`eyJhb`), so it saw no change and saved nothing. The new token was used, but reached storage only when the app next went to the background. If the app was killed before then (a crash, or a system kill while suspended), a relaunch with `reset: false` used the previous token. The same applied to a token-only `setConfig` sent in an HTTP response (WO-066)
- fix(WO-060): a `geolocation.locationAuthorizationAlert` that leaves out any of its five strings (`titleWhenOff`, `titleWhenNotEnabled`, `instructions`, `cancelButton`, `settingsButton`) now takes the SDK's default for each one missing. The dictionary was stored exactly as given. Without an `instructions` string, the app could crash with `NSInvalidArgumentException` when the SDK showed its Settings alert. The SDK shows that alert when the app lacks the permission `locationAuthorizationRequest` asks for, for example on each return to the foreground while tracking with `Always` requested and only When In Use granted. A missing title or button reached the alert as nil. A value that is not a string, such as a JSON `null`, also takes its key's default, with a warning in the log. The State now reports all five strings. A dictionary still replaces the previous one whole, so a key it leaves out takes its default, not the value an earlier call set. Keys outside the five are kept as given. A dictionary saved by an earlier release is completed on the next launch (WO-060)
- fix(WO-050): `activity.triggerActivities` now accepts the array form that the API declares and documents, e.g. `["in_vehicle", "on_foot"]`. iOS refused an array: the setting kept its previous value (by default, no filter) and only a warning in the SDK log said so. The array is now stored as the comma-separated string the SDK has always used, `"in_vehicle,on_foot"`, and the State reports that string, as on Android. Elements that are not strings are ignored (WO-050)
- fix(ios): `setConfig`, `ready` or `reset` crashed the app when the configuration held `null` for a state key: `enabled`, `isMoving`, `trackingMode`, `schedulerEnabled` or `includeDeprecatedPropertiesInDictionary`. A dictionary or array for one of those keys crashed the same way. No `try`/`catch` around the call could stop it. A `null` for a state key is now ignored, as it already was for every other configuration key. A value that is not a number, boolean or string is ignored with a warning in the log
- fix(WO-043): the scheduler now runs only on the main thread. It was driven from the main thread, from the configuration's event queue, and from whichever thread called `startSchedule()`, `stopSchedule()` or `getCurrentPosition()` (React Native's and Capacitor's module queues, Swift callers, remote commands), and nothing kept those threads apart. When a window's end was noticed off the main thread, stopping tracking waited on the main thread, and the main thread could start the next window during that wait: the stop then tore down the tracking the start had just set up, and `onSchedule` delivered the start before the stop. Two threads could also fire the same transition twice, or read the schedule while a configuration change was replacing it. Called off the main thread, `startSchedule()`, `stopSchedule()` and `ready()` now return before they take effect, in call order; read the State back on the main thread (in Swift, on the main actor). The React Native, Cordova and Flutter plugins already call them on the main thread; Capacitor does from its release that carries WO-043. A configuration that re-applies the schedule a running scheduler already holds no longer re-reads it, which could fire the open window's start a second time (WO-043)
- fix(WO-044): the scheduler could crash with a stack overflow while checking the schedule. After finding the current window it also computed the next schedule edge. When that edge had already passed, it searched again with the same time, got the same answer, and repeated until the stack ran out. Two cases reached it. A window could close during the check itself: starting tracking for it took long enough that the window's end passed before the check finished. Or two threads could check the schedule at once. The next-edge computation is removed: its result was never used (WO-044)
- fix(WO-038): the `onSchedule` event now carries the State after the transition it announces, as Android's does. The SDK took the State before the schedule started or stopped tracking, so a scheduled start arrived with `enabled: false` and a scheduled stop with `enabled: true`. An app following the documented `if (state.enabled)` check handled every start as a stop. The whole State is now current, not just `enabled`: a schedule entry that starts geofences-only tracking reports that `trackingMode`. Swift's `BGGeo.ScheduleEvent.enabled` is corrected with it (WO-038)
- fix(WO-038): when a schedule window's end is noticed after the next window has begun (back-to-back windows, or an end first noticed late, since iOS cannot wake the app at a schedule edge), the next window's start could run before the ending window's stop, leaving tracking stopped for that whole window. Now the ending window stops, then the next one starts, and their `onSchedule` events arrive in that order with `enabled: false` then `enabled: true`, as on Android. A recurring window whose end was missed until it reopened the next day now stops and starts once, where it could previously start twice. An end noticed before the next window begins no longer sends a second, spurious stop event (WO-038)
- fix(WO-041): `ready()` now clears a saved `schedulerEnabled` that has no schedule behind it, as Android always has. Until now iOS relied on a change to the schedule to clear the flag. An app that dropped its `schedule` under an earlier release (whose reset did not notify the SDK) kept reporting the scheduler as enabled. A later release that added a schedule back then resumed it with no `startSchedule()`. The check uses the state saved at launch, so a configuration that brings a schedule back does not revive the flag. It runs inside `ready()` itself, so the `State` that React Native and Cordova resolve `ready()` with is already correct. A scheduler started by `startSchedule()` before `ready()` keeps its flag. `ready()` also no longer re-reads the schedule of a scheduler that is already running. After a `startSchedule()` in that window, the re-read fired the schedule's ON transition twice: a duplicate `onSchedule` event and a second tracking start (WO-041)
- fix(WO-042): `startSchedule()` right after `ready()` could be silently ignored on a relaunch whose schedule was unchanged: React Native and Cordova resolve `ready()` about 0.75 s before the SDK has read the schedule. The scheduler reported "Scheduler #start called with an empty schedule!" and did not start that launch. This regression came with the one-commit reset (WO-039), which no longer re-reads an unchanged schedule on every launch. The scheduler now reads the configured schedule itself when it starts, as on Android. It also covers a `startSchedule()` made before `ready()`, which was ignored the same way before WO-039. Two changes bring the scheduler in line with Android. A schedule the app removed can no longer start again on a later `startSchedule()`: stopping now forgets the old schedule, so starting reads the current configuration. And a `startSchedule()` with nothing to run now turns `schedulerEnabled` off, instead of leaving it reporting a scheduler that is not running (WO-042)
- fix(WO-039): new `-[TSConfig resetWithDictionary:]` (Swift `reset(with:)`) resets the configuration to its defaults and applies a dictionary as ONE change, the counterpart of Android's `TSConfig.reset(JSONObject)`. Every plugin's `ready()` and `reset(config)` used to compose `-reset` or `-resetConfig:YES` with `-updateWithDictionary:`, and both compositions were wrong. `-reset` showed every configuration listener the defaults in between: the empty default `schedule` stopped a persisted scheduler and saved `schedulerEnabled: false`, so the scheduler never resumed on a later launch (Flutter). `-resetConfig:YES` made the update diff against the defaults, so unchanged settings re-notified on every launch — each launch re-parsed the schedule on a second thread — and a setting the new configuration omitted reverted to its default with no notification at all (React Native, Capacitor, Cordova). Listeners now hear only real changes, including a return to the default, and the result is persisted once. `-reset` and `-resetConfig:` are unchanged (WO-039)
- fix(WO-039): the motion detector now takes `activityRecognitionInterval` from the configuration when the tracking service starts. Only that key's change listener ever applied it, and only while moving, so a launch that did not change the value ran the detector at its own 10-second default. Plugins re-notifying unchanged settings on every launch had been hiding this (WO-039)

## 4.7.0 &mdash; 2026-09-23
- test(ios): make the suite independent of main-queue scheduling and of test order

## 4.6.1 &mdash; 2026-09-07
- fix(WO-018): a stationary pause no longer interrupts single-location requests. `TSStationarySentinel` exists to disengage long-lived location *streams*; it was also cancelling every in-flight single-shot request, including the `motionchange` the SDK issues at `stopTimeout` to fix the position where you stopped. Because issuing that request is what turns the radio on, its own first delivered fix was what pushed the sentinel past its window — so the pause reliably destroyed the request that had woken it. Tracking then sat in the stationary state with no stationary-region, discarding every location it received, until the app was relaunched (react-native #2655). Requests now run to their own timeout, and the radio is released when nothing is left to serve. `getCurrentPosition` and geofence trigger-location requests issued during a pause are also no longer failed with a spurious "request was cancelled". Also released as 4.5.2 on the 4.5.x line (WO-018)
- fix(WO-018): the stationary sentinel is no longer armed when no location stream is registered. With no stream there is nothing for a pause to disengage, so its only possible effect was to interrupt whatever single request had turned the radio on (WO-018)
- fix(WO-018): a stationary pause no longer parks `watchPosition` streams — only the polygon hit-tester opts in. A parked stream is un-parked only by the sentinel confirming movement, which requires deliveries on the very manager the pause stopped, so a `watchPosition`-only app went silently dead, with no error, until relaunch. This exemption was specified in the sentinel's original design and was missing from 4.5.0 (WO-018)
- fix(WO-018): a cancelled `motionchange` that has no replacement now clears the SDK's pending-request pointer, and any pending `stopOnStationary` with it. Defence-in-depth: a stale pointer vetoed the retry and every passive recovery path, and a pending stop left armed through a cancellation could later stop tracking on a moving device — persisting `enabled: false`, which a relaunch does not undo (WO-018)

## 4.6.0 &mdash; 2026-09-04
- fix(WO-014)[iOS] `requestPermission('motion')` now reports a denial as `DENIED_ALWAYS` (5) rather than `DENIED` (2). CoreMotion has no request API and never re-prompts once denied, so an iOS motion denial is permanent — only the Settings app can restore it, which is *more* permanent than Android's, where a second ask is possible. Reporting the softer status meant cross-platform apps branching on `DENIED_ALWAYS` to show a settings prompt did so on Android and silently nothing on iOS. `RESTRICTED` (1) is unchanged — system-wide Fitness Tracking being off is a different condition. The location selector and the no-argument form are unaffected (WO-014)
- fix(WO-012): changing `useSignificantChangesOnly`, and switching from location to geofences-only tracking, no longer restart the whole tracking service. Both were implemented as a full internal stop/start, whose teardown emitted a spurious `enabledchange` pair and stopped geofence monitoring — which resets each geofence's entry state, so the following start re-fired `geofenceInitialTriggerEntry` and delivered a phantom ENTER for a geofence the device had never left. Each now re-engages only the location-update mechanism. A real `stop()` still resets entry state, as before (WO-012)
- fix(WO-012): the odometer could jump by the distance to a long-abandoned location — e.g. +7.9 km on a device that had not moved — after any `stop()`/`start()` or tracking-mode round trip, and could book an entire untracked journey (stop at home, drive, start at work) as travelled distance. Resetting the odometer clears its reference point, but the next `motionchange` then substituted a stale reference from elsewhere in the SDK rather than starting fresh. A reset now means what it says: the first fix after it establishes a new reference and accumulates nothing (WO-012)
- fix(WO-012): a successful `motionchange` now advances the SDK's last-known location. It was written only by the location-update stream, so a parked device — updates off, no significant-change deliveries — could hold a last-known position hours old and arbitrarily distant for the life of the process, which fed the relaunch stationary-region placement at terminate (WO-012)
- fix(WO-012): the `motionchange` event now reports the odometer including the leg it just recorded. It was emitted before that leg was added, so breaking out of a stationary region — the largest single step the odometer takes — delivered a `motionchange` carrying the previous total, leaving the app's last-known odometer a full leg behind (WO-012)
- fix(WO-013): setting `useSignificantChangesOnly`, `pausesLocationUpdatesAutomatically`, `showsBackgroundLocationIndicator`, `disableElasticity`, `disableLocationAuthorizationAlert`, `geofenceInitialTriggerEntry` or `enableTimestampMeta` directly on `config.geolocation` from Swift or Objective-C emitted no change event, so the SDK never applied them at runtime — most visibly `showsBackgroundLocationIndicator`, which never reached CoreLocation. Cross-platform plugins (`setConfig()`) were unaffected (WO-013)
- fix(WO-001): import the persisted v4-era TSConfig on the first launch after a 4.x -> 5.x plugin upgrade instead of silently discarding it — enabled/trackingMode/schedulerEnabled, the odometer and the full config (url/headers/params/schedule/authorization/...) are carried over so a device updated OTA resumes tracking; strict no-op when v5 state already exists; the original archive is copied to `TSLocationManager:TSConfig.backup` before the first v5 write, and unarchive failures are now logged. iOS rollback is bytes-preserved, not automatic; on a license-locked App Store build the archive is backed up but not imported, and is not imported retroactively once the license is fixed (WO-001, flutter #1713)
- feat(WO-007): requestPermission accepts an optional selector — nil = everything (location per locationAuthorizationRequest, then motion), "location" = location only, "motion" = Motion & Fitness alone, resolved in the cross-platform AuthorizationStatus domain (CMAuthorizationStatus maps positionally; Authorized ⇒ Always)
- feat(WO-007): the no-argument form now tops up the motion permission after the location flow resolves — the motion prompt moves from start() to requestPermission() for apps that pre-request (dialog count unchanged; promise still resolves with the location status)
- feat(WO-007): SwiftInterface — BGGeo.Permission / BGGeo.PermissionStatus; requestPermission(_:) returns the status as a value and no longer throws on denial (aligned with the Kotlin API)

## 4.5.1 &mdash; 2026-09-01
- fix(WO-009): tracking manager now seeds `activityType` from config at init — the change-listener fires only on value transitions, so the previous hardcoded `AutomotiveNavigation` governed every steady-state launch and road-snapped iOS tracks regardless of the configured value (flutter #1707). Apps that never configure `activityType` now track with the documented default `Other` (no road-snapping) instead of `AutomotiveNavigation`. As a safety net, `startUpdatingLocation` also re-asserts the configured value on every tracking engage.

## 4.5.0 &mdash; 2026-08-30
- feat(WO-006): pause location updates in polygon geofence when the sentinel says the device has stopped
- feat(WO-006): TSStationarySentinel — detect stationarity iOS refuses to report

## 4.4.5 &mdash; 2026-08-27
- fix: getCurrentPosition gate failure must never resolve from cache; source the freshest cached fix

## 4.4.4 &mdash; 2026-08-26
- fix: getCurrentPosition returns cached fix at timeout instead of 408; stop erasing LRS cache

## 4.4.2 &mdash; 2026-08-04
- feat(motion): add activities[] to location + activitychange; log raw CMMotionActivity
- fix(tracking): recover from stationary-with-no-region wedge after failed motionchange fetch

## 4.4.1 &mdash; 2026-07-27
- test(ios): fix TSHttpService_Tests 401 flake (cold main-queue stall); partial
- test(ios): restore process-global state between test classes; 18 failures ->
- fix(ios): watchPosition must stream until stopWatchPosition, not stop at 60s
- fix(ios): stop watchPosition crash when a stream is torn down mid-emission
- Add insertLocation test feature to context menu in settings screen

## 4.4.0 &mdash; 2026-07-24
- feat: implement insertLocation (was an unimplemented stub that hung callers)
- fix: poisoned lastLocation from clock skew

## 4.3.0 &mdash; 2026-07-12
- feat(data): getLocations(query) — paged/queryable location reads (iOS)

## 4.2.1 &mdash; 2026-06-23
- fix(persistence): honor persistMode for all location types; persistMode-aware getCurrentPosition/watchPosition.

Geofence and motionchange locations were force-persisted (and uploaded) regardless of PersistenceConfig.persistMode, because the per-request persist flag was mapped onto the persistMode force-override in TSDataStore. forcePersist
is now derived from location type (Current/Watch only); geofence/motionchange route through shouldPersist: and honor
persistMode. Also fixes the direct force:YES motionchange re-persist in TSTrackingService.

    getCurrentPosition/watchPosition gain explicit-vs-omitted persist semantics via TSConfig.resolvePersistForUserReq
uest:provided: — an explicit persist overrides persistMode + enabled; an omitted value follows the location bucket (e
nabled && persistMode in {All, Location}). Adds a persistProvided tri-state to TSCurrentPositionRequest/TSWatchPositi
onRequest and threads persist: Bool? through SwiftInterface.

    Adds TSPersistMode_Pipeline_Tests integration coverage (persistMode pipeline + resolver + maxRecordsToPersist:0 m
aster switch).

## 4.2.0 &mdash; 2026-06-22
- feat: add onLocationFilter event for filter-rejected locations
- fix: Remove SwiftUI being imported by TSLocationManager.xcframework

## 4.1.10 &mdash; 2026-06-12
- chore(DemoApp2): point tracker host back at production
- feat(DemoApp2): odometerPolicy picker + labeled policy controls in Settings
- test(ios): odometer policy, Kalman seed, geofence-exit coverage
- feat(ios): apply odometerPolicy in TSLocationFilter odometer path
- feat(ios): add geolocation.filter.odometerPolicy config option
- Publish changelog to dist repo as CHANGELOG-iOS.md

## 4.1.6 &mdash; 2026-04-20
- test: drain main queue in flushForTesting to deflake LRS tests

## 4.1.3 &mdash; 2026-04-16
- DemoApp2: fix tracking-mode toggle and add lily-pad geofence test
- remove unused import in TSReachability.m

## 4.1.2 &mdash; 2026-04-10
- feat: recorded_at respects timestampFormat, expose recordedAt on event wrappers
- feat: add PersistenceConfig.timestampFormat option
- Increase wait time when verifying checksum

## 4.1.1 &mdash; 2026-04-08
- make getCurrentPosition gates more stricts in demo app
- Dave's deep dive docs
- feat(licensing): semver-aware validation + polygon-geofencing entitlement enforcement

## 4.1.0 &mdash; 2026-04-06
- feat: replace CocoaLumberjack with custom SQLite-backed logger (TSNativeLogger)

## 4.0.32 &mdash; 2026-04-05
- Clean docs, prepare for Dave's deep dive reports

## 4.0.31 &mdash; 2026-04-02
- Update panel images
- docs: rewrite README with setup, build, test, publish sections
- remove Pods from version control
- Migrate isPowerSaveMode -> new DeviceSettings class
- feat(State): add isFirstBoot property
- chore: pod install (regenerate Pods from Podfile.lock)
- feat(Geofence): add entryState, stateUpdatedAt, hits from TSGeofence
- refactor(Geofence): remove unnecessary dict initializer
- Revert "feat(Geofence): make dict initializer public"
- feat(Geofence): make dict initializer public
- feat(GeofenceEvent): add geofence: BGGeo.Geofence property; add dict init to Geofence
- feat(LocationEvent): add GeofenceTrigger nested struct and mock property
- Add typed State struct, remove getStationaryLocation()
- Rename ConnectivityChangeEvent.hasConnection → isConnected
- Align Swift API naming with Kotlin for cross-platform parity
- Type GeofenceEvent.location as LocationEvent instead of raw dictionary
- Add age and extras properties to LocationEvent
- Add uuid property to LocationEvent
- Add resetOdometer(), type authorization returns with CoreLocation enums
- Move DocsExamplesCompileTest to DemoApp2Tests target
- Add query params to Logger.getLog/emailLog, add uploadLog method
- Update CHANGELOG for 4.0.30
- Remove dead BackgroundGeolocationPlugin class name check
- Add retry to asset checksum verification in publish-ios.sh
- Update CHANGELOG for 4.0.29
- Set framework IPHONEOS_DEPLOYMENT_TARGET to 13.0 to match podspec
- Update CHANGELOG for 4.0.27
- Remove CocoaPods Swift subspec -- SwiftInterface is SPM-only
- Add --local flag to build-ios.sh for local SPM testing
- Don't commit version wtih --bump and --dry-run
- Update CHANGELOG for 4.0.24
- Clean stale entries from Unreleased section
- Add changelog generation to publish script

## 4.0.30 &mdash; 2026-03-26
- Fix Capacitor validation
- Add retry to asset checksum verification in publish-ios.sh

## 4.0.29 &mdash; 2026-03-26
- Set framework IPHONEOS_DEPLOYMENT_TARGET to 13.0 to match podspec

## 4.0.27 &mdash; 2026-03-26
- Remove CocoaPods Swift subspec -- SwiftInterface is SPM-only

## 4.0.25 &mdash; 2026-03-26
- Clean stale entries from Unreleased section
- Add changelog generation to publish script

## 4.0.24 &mdash; 2026-03-25
- Don't show location authorization nag-dialog while !config.enabled

## 4.0.23 &mdash; 2026-03-25
- Hardcode static URLs and license in podspec template
  Remove unnecessary ENV-based templating for homepage, documentation,
  social media URLs, and license fields — these never change between
  releases.
- Fix requestPermission() 30s timeout when user declines Always upgrade
  The upgrade-decline detection in applicationDidBecomeActive was gated
  behind a config.enabled check, so calling requestPermission() before
  ready() (config not enabled) caused the pending request to never resolve.
  Move in-flight authorization request lifecycle (Ask Next Time reset and
  upgrade-decline detection) above the config.enabled/automaticPromptEnabled
  guards so pending requests always complete regardless of tracking state.
- Add transistorAuthorizationToken param to ready()
  BGGeo.ready() now accepts an optional TransistorToken that auto-configures
  http.url and authorization (strategy, tokens, refreshUrl, refreshPayload,
  expires). The token rewrite always applies regardless of reset flag, since
  tokens may refresh between launches.
  DemoApp updated to use the new param, removing manual auth setup from
  the config closure.
  Doc test generator updated to handle bare ready() → ready { _ in }
  conversion for the new required-closure signature.
- Logger.log() accepts LogLevel enum instead of raw String
  The public log() method now takes a LogLevel enum value, preventing
  typos in level strings. Convenience methods (debug, info, warn, error,
  notice) still delegate directly to the ObjC layer via string tags.
  Added LogLevel.tag computed property to map enum cases to the ObjC
  string constants expected by TSLocationManager.log:message:.
- Logger.log() accepts LogLevel enum instead of raw String
  The public log() method now takes a LogLevel enum value, preventing
  typos in level strings. Convenience methods (debug, info, warn, error,
  notice) still delegate directly to the ObjC layer via string tags.
  Added LogLevel.tag computed property to map enum cases to the ObjC
  string constants expected by TSLocationManager.log:message:.
- Add convenience logging methods to Logger (debug, info, warn, error, notice)
  Thin wrappers over log(_:message:) matching the TS and Kotlin SDKs,
  so Swift developers can write bgGeo.logger.debug("msg") instead of
  bgGeo.logger.log("debug", message: "msg").
- Gitignore auto-generated DocsExamplesCompileTest.swift
  This file is regenerated by scripts/generate_docs_compile_test_swift.py
  from docs-db YAML files and should not be tracked.
- Add ready(reset:configure:), type-safe enums, and event improvements
  SwiftInterface API improvements:
  - BGGeo.ready(reset:configure:): config closure is now required (no bare
    ready()). reset=true (default) applies config every launch; reset=false
    applies only on first install, using persisted config on subsequent boots.
  - HttpConfig.method: String → HttpMethod enum (.post, .put, .patch)
  - GeolocationConfig.locationAuthorizationRequest: String →
    LocationAuthorizationRequest enum (.always, .whenInUse, .any)
  - PersistenceConfig.locationsOrderDirection: String →
    LocationsOrderDirection enum (.ascending, .descending)
  - ScheduleEvent: add typed enabled/trackingMode properties
  - AuthorizationEvent: add isSuccess computed property
  - HeartbeatEvent: add typed locationEvent property
  DemoApp updated to use ready(reset: false) { } pattern, replacing
  manual isFirstBoot guard.
  Doc compile test generator updated with Android-only detection and
  expanded to 110 test methods.
- Add pure-Swift Geofence API, removeListeners(), and docs compile verification
  - Geofence struct: add public initializers for circle and polygon geofences
    so developers never need to touch TSGeofence.h directly. GeofenceManager.add()
    and addAll() now accept Geofence instead of TSGeofence.
  - BGGeo.removeListeners(): new method to bulk-remove all event listeners,
    delegates to TSEventManager.removeListeners.
  - generate_docs_compile_test_swift.py: extracts swift: blocks from docs-db
    YAML files and generates DocsExamplesCompileTest.swift for compile verification.
  - DemoApp updated to use pure-Swift Geofence API.
- Add SwiftInterface: pure Swift API for SwiftUI developers
  Introduces a thin Swift proxy layer (BGGeo) wrapping the ObjC TSLocationManager
  singleton with idiomatic Swift patterns: async/await, closure-based event listeners
  with auto-cleanup EventSubscription tokens, typed config sub-modules, and Swift
  structs for all event types.
  - 27 new Swift files in SwiftInterface/ (Config/, Events/, plus module proxies)
  - Token-based event listener lifecycle (TSEventManager returns UUID tokens)
  - ObjC onX methods now return NSString* token (backwards-compatible)
  - Sub-objects: config, logger, store, geofences, authorization, sensors, app
  - TransistorAuthorizationService for demo server auth
  - DemoApp2 fully migrated to new Swift API
  - Removed old SwiftOverlay/TSLocationEvent+Swift.swift
  - Updated CLAUDE.md with SwiftInterface sync instructions
- Rename '## Unreleased' to versioned heading at publish time
  Updates both the private and public CHANGELOG.md, replacing
  '## Unreleased' with '## X.Y.Z &mdash; YYYY-MM-DD' before copying
  to the public repo.
- Add pod install to setup script
- Add setup script and Install section to README
- Add post-commit hook to auto-update CHANGELOG.md
  Appends commit messages under an "## Unreleased" section (created if
  missing). Skips merge commits, strips Co-Authored-By lines, indents
  multi-line bodies. Amends the commit to include the changelog update.
  Set core.hooksPath with: git config core.hooksPath scripts/hooks
- Add JSON POST body support to authorization token refresh.  Port Android SDK behavior: when refreshHeaders contains "Content-Type: application/json", serialize refreshPayload as a JSON body instead of form-encoded. Unrecognized content types fall back to form-encoded for backward compatibility.

## 4.0.22 &mdash; 2026-03-23
- Add watchdog timer for HttpService.  
- ensure http timeoutSeconds is used.
- Fix Capacitor licensing

## 4.0.21 &mdash; 2026-02-26
* Fix bug in geofence event-handling when booted due to geofence event (monitoredGeofences cache is empty).

## 4.0.20 &mdash; 2026-02-24
* Guard against posibility of creating `CLLocationManager` instances on background threads.  Can happen if getCurrentPosition called before ready.
* LocationFilter enabled by default: v5 introduces an on-device geolocation.filter layer (Kalman + kinematic/outlier logic) which can change which samples are delivered to onLocation and how distance deltas are smoothed/adjusted.
* Adaptive default for non-high accuracy: When geolocation.desiredAccuracy is not High/Navigation and the app has not explicitly configured geolocation.filter, the default geolocation.filter.policy now auto-relaxes to PassThrough to avoid overly aggressive rejection on low/medium accuracy profiles.
* Preserve v4 behavior: Set geolocation.filter.policy = PassThrough (and optionally disable Kalman / thresholds) to retain pre-v5 “raw” location behavior.

## 4.0.18 &mdash; 2026-02-21
* messed up build

## 4.0.17 &mdash; 2026-02-21
* loosen TSMotionChangeRequest props (desiredAccuracy 10 -> 20)
* Support sparse config updates on LocationFilter

## 4.0.16 &mdash; 2026-02-16
* Don't enforce JWT format for access-token in TSAuthorization

## 4.0.15 &mdash; 2026-02-15
* Fix bugs in TSLocationRequestService location-satisfier

## 4.0.14 &mdash; 2026-02-07
* Fix bug in Geofence DWELL not firing after refactor of TSLocationRequestService

## 4.0.13 &mdash; 2026-02-04
* Fix single-location request on first launch after install.

## 4.0.12 &mdash; 2026-01-28
* Fix bug in iOS License Validation Failure modal dialog interfering with React Native app launching.  Change to less intrusive alert mechanism.
* Fix bug returning wrong data-structure to watchPosition callback.
* Fix first-launch issue with initial call to `.start()`.
* Fix config.authorization bug (refreshPayload and refreshHeaders being ignored).
* Fix bug in `setOdometer` not resolving its `Promise`

## 4.0.11 &mdash; 2026-01-26
* Fix bug in TSAuthorizationConfig.  was providing custom implementation of updateWithDictionary.  Totally unnecessary since TSConfigModuleBase handles all that under the hood.

## 4.0.9 &mdash; 2026-01-20
* Fixed bug in [TSConfig reset] resetting state params (enabled, isMoving, schedulerEnabled).  It should only reset compound-config modules.
* Implemented isTestFlight detection with "sandboxReceipt"


