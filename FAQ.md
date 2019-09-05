#### Contents

- [The Firebase dependencies are outdated in the Emarsys SDK.  When will you release a new version with up-to-date dependencies?](#the-firebase-dependencies-are-outdated-in-the-emarsys-sdk--when-will-you-release-a-new-version-with-up-to-date-dependencies)
- [The default EmarsysMessagingService that ships with the Emarsys SDK does not suite our requirements, we need extra features. How can these features be included in the service?](#the-default-emarsysmessagingservice-that-ships-with-the-emarsys-sdk-does-not-suite-our-requirements-we-need-extra-features-how-can-these-features-be-included-in-the-service)
- [I get a 'Could not find firebase-core' error in gradle when trying to integrate the SDK.](#i-get-a-could-not-find-firebase-core-error-in-gradle-when-trying-to-integrate-the-sdk)
- [Push messages don't arrive to the device](#push-messages-dont-arrive-to-the-device)
- [Missing Push tokens](#missing-push-tokens)
- [Missing messageOpen events](#missing-messageopen-events)


#### The Firebase dependencies are outdated in the Emarsys SDK.  When will you release a new version with up-to-date dependencies?

We are trying our best to keep our dependencies up-to-date by periodically releasing new SDK versions with updated dependency versions.

If it is urgent and you cannot wait till the new release, you can manually exclude the transitive dependencies in your module-level gradle file and add the Firebase dependencies manually.

You should replace the + signs with the most recent concrete versions.

```groovy
dependencies {
    implementation('com.emarsys:emarsys-sdk:+', {
        exclude group: 'com.google.firebase', module: 'firebase-core'
        exclude group: 'com.google.firebase', module: 'firebase-messaging'
    })
 
    implementation 'com.google.firebase:firebase-core:+'
    implementation 'com.google.firebase:firebase-messaging:+'
 }
```

#### The default `EmarsysMessagingService` that ships with the Emarsys SDK does not suite our requirements, we need extra features. How can these features be included in the service?

The main purpose of the default FCM services in the SDK is to provide an implementation that works for you out of the box when integrating the SDK. We try to keep the services generic so that they suite the default use cases of our customers. If you have special requirements, we suggest implementing your own Firebase services based on our default implementation. When implementing your own FCM service, make sure to handle messageOpens correctly.

Here is a detailed example of how your implementation should look like:
```java

public class CustomMessagingService extends FirebaseMessagingService {

    @Override
    public void onNewToken(String token) {
        super.onNewToken(token);

        Emarsys.Push.setPushToken(token);
    }

    @Override
    public void onMessageReceived(RemoteMessage remoteMessage) {
        super.onMessageReceived(remoteMessage);

        boolean handledByEmarsysSDK = EmarsysMessagingServiceUtils.handleMessage(
                this,
                remoteMessage);

        if (!handledByEmarsysSDK) {
            //handle your custom push message here
        }
    }
}
```
Emarsys SDK handles push messages received from Emarsys by default, if you have the same implementation as in the above example, otherwise you have to track message opens by calling `trackMessageOpen` method and also make sure of displaying the push.

In addition make sure that in `AndroidManifest.xml` you register your own custom messaging service instead of the Emarsys one, see the example [here](https://github.com/emartech/android-emarsys-sdk/blob/master/sample/src/main/AndroidManifest.xml#L39).



#### I get a 'Could not find firebase-core' error in gradle when trying to integrate the SDK.

This is not a Emarsys, but a Firebase issue, consult the Firebase [documentation](https://firebase.google.com/docs/cloud-messaging/android/client "FCM Documentation") to solve the problem.


#### Push messages don't arrive to the device

Did you download `google-services.json`? If not please follow the Firebase [documentation](https://firebase.google.com/docs/cloud-messaging/android/client "FCM Documentation") to setup your app with Firebase first.
Make sure the connection to Firebase is not limited by company firewall rules.
Make sure you see push tokens in your SDK Logs inside Mobile Engage UI


#### Missing Push tokens
Make sure you registered our `EmarsysMessagingService` in your `AndroidManifest.xml`.


#### Missing messageOpen events
Make sure you registered our `EmarsysMessagingService` in your `AndroidManifest.xml`.