## Android 12 changes
With the arrival of the Android 12 several features of the SDK broke. Version 3.1.0 of the SDK fixes these problems. Here is a short list of what is affected:
### Push sending
[With the restrictions to the foreground services](https://developer.android.com/about/versions/12/behavior-changes-12#foreground-service-launch-restrictions) push messages can no longer start the application. We applied the required changes in the SDK so this feature keeps on functioning.
### Geofence
Starting with Android 12 geofence now requires the coarse location permission to operate. For more information please visit [this wiki page](https://github.com/emartech/android-emarsys-sdk/wiki#requirements). Developer page on this topic: [Documentation](https://developer.android.com/about/versions/12/approximate-location)