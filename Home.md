#### Contents
- [1. First steps](#1-first-steps)
    - [1.1 Initialization](#11-initialization)
    - [1.2 Completion Listener](#12-completionlistener)
    - [1.3 setContact](#13-setcontact)
    - [1.4 setAuthenticatedContact](#14-setauthenticatedcontact)
    - [1.5 clearContact](#15-clearcontact)
    - [1.6 trackCustomEvent](#16-trackcustomevent)
    - [1.7 enableVerboseConsoleLogging](#17-enableverboseconsolelogging)
- [2. Push](#2-push)
    - [2.1 setPushToken](#21-setpushtoken)
    - [2.2 getPushToken](#22-getpushtoken)
    - [2.3 clearPushToken](#23-clearpushtoken)
    - [2.4 trackMessageOpen](#24-trackmessageopen)
    - [2.5 setNotificationEventHandler](#25-setnotificationeventhandler)
    - [2.6 setSilentMessageEventHandler](#26-setsilentmessageeventhandler)
    - [2.7 setNotificationInformationListener](#27-setnotificationinformationlistener)
    - [2.8 setSilentNotificationInformationListener](#28-setsilentnotificationinformationlistener)
- [3. InApp](#3-inapp)
    - [3.1 Overlay In-App](#31-overlay-in-app)
        - [3.1.1 pause](#311-pause)
        - [3.1.2 resume](#312-resume)
        - [3.1.3 setEventHandler](#313-seteventhandler)
    - [3.2 Inline In-App](#32-inline-in-app)
- [4. Predict](#4-predict)
    - [4.1 Initialization](#41-initialization)
    - [4.2 trackCart](#42-trackcart)
    - [4.3 trackPurchase](#43-trackpurchase)
    - [4.4 trackItemView](#44-trackitemview)
    - [4.5 trackCategoryView](#45-trackcategoryview)
    - [4.6 trackSearchTerm](#46-tracksearchterm)
    - [4.7 trackTag](#47-tracktag)
    - [4.8 recommendProducts](#48-recommendproducts)
        - [4.8.1 recommendationLogic](#481-recommendationlogic)
        - [4.8.2 recommendationFilters](#482-recommendationfilters)
        - [4.8.3 limit](#483-limit)
        - [4.8.4 resultListener](#484-resultlistener)
        - [4.8.5 availabilityZones](#485-availabilityzones)
    - [4.9 trackRecommendationClick](#49-trackrecommendationclick)
    - [4.10 variants](#410-variants)
- [5. DeepLink](#5-deeplink)
    - [5.1 Handle DeepLink tracking](#51-handle-deeplink-tracking)
- [6. ApplicationCode and merchantId change](#6-ApplicationCode-and-merchantId-change)
- [7. Inbox](#7-inbox)
    - [7.1 Device Centric Inbox](#71-device-centric-inbox) 
        - [7.1.1 fetchNotifications](#711-fetchnotifications)
        - [7.1.2 resetBadgeCount](#712-resetbadgecount)
        - [7.1.3 trackNotificationOpen](#713-tracknotificationopen)
    - [7.2 MessageInbox](#72-messageinbox) 
        - [7.2.1 fetchMessages](#721-fetchmessages)
        - [7.2.2 addTag](#722-addtag)
        - [7.2.3 removeTag](#723-removetag)
- [8. Geofence](#8-geofence)
    - [8.1 enable](#81-enable)
    - [8.2 disable](#82-disable)
    - [8.3 isEnabled](#83-isenabled)
    - [8.4 setEventHandler](#84-seteventhandler)
    - [8.5 initialEnterTriggerEnabled](#85-initialentertriggerenabled)
- [9. Testing](#9-testing)
- [10. On Event Action](#10-on-event-action)
    - [10.1 setOnEventActionEventHandler](#101-setoneventactioneventhandler)

### 1. First steps
A Sample Application using the Emarsys SDK is available [here](https://github.com/emartech/android-emarsys-sdk/tree/master/sample). The Sample Application provides examples of how you can use the various features of the Emarsys SDK in a real application and what steps are needed e.g. to be able to receive push messages.

#### 1.1 Initialization
To configure the SDK, you should do the following in the `onCreate` method in the **application class**:
> __`Note`__
>  
> mobileEngageApplicationCode: is needed if you want to use Mobile Engage features
>
> predictMerchantId: is needed if you want to use Predict features
>
> inAppEventHandler: is needed if you want to handle user actions on the inApp messages
>
> notificationEventHandler: is needed if you want to handle user actions on the push messages

###### Java
```java
public class SampleApplication extends Application {

private static final String TAG = "SampleApplication";

@Override
public void onCreate() {
super.onCreate();
    EmarsysConfig config = new EmarsysConfig.Builder()
    .application(this)
    .mobileEngageApplicationCode(<applicationCode:String?>)
    .contactFieldId(<contactFieldId: Integer>)
    .predictMerchantId(<predictMerchantId:String?>)
    .inAppEventHandler(getInAppEventHandler())
    .notificationEventHandler(getNotificationEventHandler())
    .build();

    Emarsys.setup(config);
    }
}
```

###### Kotlin
```kotlin
class SampleApplication: Application() {

    override fun onCreate() {
    super.onCreate()
    val config = EmarsysConfig.Builder()
    .application(this)
    .mobileEngageApplicationCode(<applicationCode: String?>)
    .contactFieldId(<contactFieldId: Integer>)
    .predictMerchantId(<predictMerchantId:String?>)
    .inAppEventHandler(getInAppEventHandler())
    .notificationEventHandler(getNotificationEventHandler())
    .build()
    Emarsys.setup(config)
    }
}
```

#### 1.2 CompletionListener
Most calls can receive a `completionListener` as parameter, that you can use to track our calls. The `CompletionListener` defines one
method:

###### Java
```java
@Override
public void onCompleted(@Nullable Throwable errorCause) {
    if(errorCause != null){
        Log.e(TAG, error.getMessage(), error);
    }
}
```

#### 1.3 setContact
After the application setup is finished, you can use `setContact` method to identify the user with a `contactFieldValue`. 

Without contact identification all tracked events will be linked to an anonymous contact in Mobile Engage and will rely on visitor cookies in case of Predict. Please note that `contactFieldValue` parameter is required, but the [CompletionListener](#32-completionlistener) is optional.

###### Java
```java
Emarsys.setContact(String contactFieldValue, CompletionListener completionListener);
```
###### Kotlin
```kotlin
Emarsys.setContact(contactFieldValue: String, completionListener: CompletionListener? = null)
```

#### 1.4 setAuthenticatedContact

> __`Note`__
>  
> At the current time Predict does not support authenticating users with Open ID Connect, identifying a contact with `setAuthenticatedContact` will disable the usage of Predict features!

After the application setup is finished, you can use `setAuthenticatedContact` method to identify the user with an `openIdToken`. 

More information about Open ID Connect can be found [here](https://github.com/emartech/android-emarsys-sdk/wiki/Open-Id-Authentication).

Without contact identification all tracked events will be linked to an anonymous contact in Mobile Engage and will rely on visitor cookies in case of Predict. Please note that `openIdToken` parameter is required, but the [CompletionListener](#32-completionlistener) is optional.

###### Java
```java
Emarsys.setAuthenticatedContact(String openIdToken, CompletionListener completionListener);
```
###### Kotlin
```kotlin
Emarsys.setAuthenticatedContact(openIdToken: String, completionListener: CompletionListener? = null)
```

#### 1.5 clearContact
When the user signs out, we should use the `clearContact` method with the [CompletionListener](#12-completionlistener) which is optional. The method is going to automatically log in an anonymous user instead of the one leaving.
> __`Note`__
>  
> You only need to call clearContact when you explicitly want to sign out the contact from Emarsys even if the user isn’t logged in into your application.

###### Java
```java
Emarsys.clearContact(CompletionListener completionListener);
```

###### Kotlin
```kotlin
Emarsys.clearContact(completionListener: CompletionListener? = null)
```

#### 1.6 trackCustomEvent
If you want to track custom events, the `trackCustomEvent` method should be used, where the `eventName` parameter is required, but the `attributes` and the [CompletionListener](#12-completionlistener) are optional.

###### Java
```java
Emarsys.trackCustomEvent(String eventName, Map<String,String> attributes, CompletionListener completionListener);
```
###### Kotlin
```kotlin
Emarsys.trackCustomEvent(eventName: String, attributes: Map<String, String>?, completionListener: CompletionListener? = null)
```

#### 1.7 enableVerboseConsoleLogging
> __`Note`__
>
> Console logging is only available in DEBUG mode!


If you want to see more logs from the Emarsys SDK, you can call `enableVerboseConsoleLogging` on the `EmarsysConfigBuilder`. After this, all the logs generated by the SDK will also be sent to your console.
###### Java
```java
    new EmarsysConfig.Builder()
    .enableVerboseConsoleLogging()
    .build();
```

###### Kotlin
```kotlin
    EmarsysConfig.Builder()
    .enableVerboseConsoleLogging()
    .build()
```
### 2. Push

> __`Note`__
>  
> The SDK sends an AppEvent action on every interaction with the push notification. (buttons click or click on the push itself)
>
> Event name is: `push:click`, and the payload is the whole rootParameters.
>
> If the push also contains an AppEvent, then the callback will be called twice, where the first one will be the `push:clicked`.
>
> Make sure, that if you are supporting android API levels > 26, [set up your notification channels](https://github.com/emartech/android-emarsys-sdk/wiki/Android-Oreo-Channels#setting-up-notification-channels) within your application.

#### 2.1 setPushToken
The Emarsys SDK automatically handles `setPushToken` for the device and it is recommended to leave this to the SDK. However if you have your custom implementation of  [MessagingService](https://github.com/emartech/android-emarsys-sdk#java), please use the `setPushToken()` method, where [CompletionListener](#12-completionlistener) parameter is optional, to set the `pushToken`.

###### Java
```java
Emarsys.getPush().setPushToken(String pushToken,CompletionListener completionListener);
```

###### Kotlin
```kotlin
Emarsys.push.setPushToken(pushToken: String, completionListener: CompletionListener? = null)
```

#### 2.2 getPushToken
The pushToken value can be retreived by this method.


###### Java
```java
Emarsys.getPush().getPushToken();
```

###### Kotlin
```kotlin
Emarsys.push.pushToken
```

#### 2.3 clearPushToken
If you want to remove `pushToken` for the Contact, please use `clearPushToken()` method where [CompletionListener](#12-completionlistener) parameter is optional.

> __`Note`__
>  
> To use `clearPushToken` you have to disable the automatic setPushTokenHandling, using `disableAutomaticPushTokenSending` during the setup or the SDK is going to eventually set a new push token automatically.
> Please consider that in this case, you have to set the push token manually, like in the [MyMessagingService example](https://github.com/emartech/android-emarsys-sdk#22-firebase "MyMessagingService").

###### Java
```java
Emarsys.getPush().removePushToken(CompletionListener completionListener);
```

###### Kotlin
```kotlin
Emarsys.push.removePushToken(completionListener: CompletionListener? = null)
```

#### 2.4 trackMessageOpen
The Emarsys SDK automatically handles whether the push messages have been opened, however, if you want to track it manually the `trackMessageOpen` method should be used, where the `intent` parameter is required but the [CompletionListener](#12-completionlistener) is optional.

###### Java
```java
Emarsys.getPush().trackMessageOpen(Intent intent, CompletionListener completionListener);
```

###### Kotlin
```kotlin
Emarsys.push.trackMessageOpen(intent: Intent, completionListener: CompletionListener? = null)
```


#### 2.5 setNotificationEventHandler
In order to react to an event, triggered by a push notification message, you can register for it using the setNotificationEventHandler method.

###### Java
```java
Emarsys.getPush().setNotificationEventHandler(EventHandler notificationEventHandler);
```

###### Kotlin
```kotlin
Emarsys.push.notificationEventHandler(notificationEventHandler: EventHandler)
```


#### 2.6 setSilentMessageEventHandler
In order to react to an event triggered by the silent message, you can register for it using the `setSilentMessageEventHandler` method.
The eventHandler is a callback for a silent message event.


###### Java
```java
Emarsys.getPush().setSilentMessageEventHandler(EventHandler silentMessageEventHandler);
```

###### Kotlin
```kotlin
Emarsys.push.silentMessageHandler(silentMessageEventHandler: EventHandler)
```


#### 2.7 setNotificationInformationListener
In case you need information about the received message, you can set your `NotificationInformationListener` implementation as a callback to our Emarsys.push and we will call the method of the listener with a NotificationInformation object.


###### Java
```java
Emarsys.getPush().setNotificationInformationListener(NotificationInformationListener notificationInformationListener);
```

###### Kotlin
```kotlin
Emarsys.push.notificationInformationListener(notificationInformationListener: NotificationInformationListener)
```


#### 2.8 setSilentNotificationInformationListener
In case you need information about the received message, you can set your `NotificationInformationListener` implementation as a callback to our Emarsys.push and we will call the method of the listener with a NotificationInformation object.


###### Java
```java
Emarsys.getPush().setSilentNotificationInformationListener(NotificationInformationListener silentNotificationInformationListener);
```

###### Kotlin
```kotlin
Emarsys.push.silentNotificationInformationListener(silentNotificationInformationListener: NotificationInformationListener)
```

### 3. InApp
#### 3.1 Overlay In-App
#### 3.1.1 pause
When a critical activity starts and should not be interrupted by InApp, use `pause` to pause InApp messages.

###### Java
```java
Emarsys.getInApp().pause();
```

###### Kotlin
```kotlin
Emarsys.inApp.pause()
```

#### 3.1.2 resume

In order to show inApp messages after being paused, use the `resume` method.

###### Java
```java
Emarsys.getInApp().resume();
```

###### Kotlin
```kotlin
Emarsys.inApp.resume()
```

#### 3.1.3 setEventHandler

In order to react to an event, triggered by the InApp message, you can register for it using the `setEventHandler` method.

###### Java
```java
Emarsys.getInApp().setEventHandler(EventHandler() {
    
    @Override
    public void handleEvent(String eventName, @Nullable JSONObject payload) {
        ...
    }
});
```

###### Kotlin
```kotlin
Emarsys.inApp.setEventHandler { eventName, payload -> ...}
```
#### 3.2 Inline In-App
In-App message, that takes place in the application's view hierarchy. Multiple inline In-App components are allowed in one screen.


##### 3.2.1 Implementation
There are three ways to implement the inline In-App.
  - First way is from XML, this way onAppEventListener, onCompletionListener and onCloseListener cannot be set.
  - Secondly is completely from code, this way it could be set up by its constructor.
  - The last one is the mixed setup, for this the view could be created in XML, then the listeners should be set by code.

##### 3.2.1 loadInAppWithViewId
In order to load the inline In-App, the `loadInApp` must be called with the corresponding viewId. When the view is created from XML and this value has been set, this call is unnecessary.
###### Java
```java
InlineInAppView inlineInAppView = new InlineInappView(Context context);
inlineInAppView.loadInApp(String viewId);
```
###### Kotlin
```kotlin
val inlineInAppView = InlineInAppView(context: Context)
inlineInAppView.loadInApp(viewId: String)
```
##### 3.2.2 appEventListener
In order to react to an event triggered from the In-App message, register an `onAppEventListener`. 
The `onAppEventListener` is a callback for an In-App message event.

###### Java
```java
inlineInAppView.setOnAppEventListener((<String property>, <JSONObject jsonObject>) -> {
            ...
        });
```
###### Kotlin
```kotlin
inlineInApp.onAppEventListener = { property: String?, json: jsonObject ->
    ...
}
```
##### 3.2.3 onCompletionListener
The `onCompletionListener` is triggered when the inline In-App message is loaded.

###### Java
```java
inlineInAppView.setOnCompletionListener(<Throwable errorCause> -> {
            ...
        });
```
###### Kotlin
```kotlin
inlineInApp.onCompletionListener = CompletionListener { throwable: Throwable? ->
    ...
}
```
##### 3.2.4 onCloseListener
The `onCloseListener` is triggered when the close button has been clicked on the inline In-App message.

###### Java
```java
inlineInAppView.setOnCloseListener(() -> {
    ...
});
```
###### Kotlin
```kotlin
inlineInApp.onCloseListener = {
    ...
}
```

### 4 Predict

We won't go into the details to introduce how Predict works, and what its capabilities are, rather we aim to explain the mapping between the Predict commands and our interface.
Please visit Predict's [documentation](https://dev.emarsys.com/v2/web-extend-command-reference "Predict documentation") for more information.

#### 4.1 Initialization
To use the Predict functionality you have to set up your `merchantId` during the initialization of the SDK.
In order to track Predict events, you can use the methods available on our Predict interface.

> __`Note`__
>  
> In case you don't use our Mobile Engage solution, please make sure that Firebase is set up because it is needed for device identification.
>
> Find help for Firebase integration [here](https://firebase.google.com/docs/android/setup "Firebase integration").

#### 4.2 trackCart
When you want to track the cart items in the basket, you can call the `trackCart` method with a list of CartItems. `CartItem` is an interface
that can be used in your application for your own CartItems and then simply use the same items with the SDK.

###### Java
```java
Emarsys.getPredict().trackCart(List<CartItem> items);
```

###### Kotlin
```kotlin
Emarsys.predict.trackCart(items: List<CartItem>)
```

#### 4.3 trackPurchase

To report a purchase event, you should call `trackPurchase` with the items purchased and with an `orderId`.

###### Java
```java
Emarsys.getPredict().trackPurchase(String orderId, List<CartItem> items);
```

###### Kotlin
```kotlin
Emarsys.predict.trackPurchase(orderId: String, items: List<CartItem>)
```

#### 4.4 trackItemView

If an item was viewed, use the `trackItemView` method with an `itemId` as a required parameter.

###### Java
```java
Emarsys.getPredict().trackItemView(String itemId);
```

###### Kotlin
```kotlin
Emarsys.predict.trackItemView(itemId: String)
```

#### 4.5 trackCategoryView

When the user navigates between the categories, you should call `trackCategoryView` in every navigation. Be aware to send `categoryPath`
in the required format. Please visit [Predict's documentation]((https://dev.emarsys.com/v2/web-extend-command-reference) "Predict documentation") for more information .

###### Java
```java
Emarsys.getPredict().trackCategoryView(String categoryPath)
```

###### Kotlin
```kotlin
Emarsys.predict.trackCategoryView(categoryPath: String)
```

#### 4.6 trackSearchTerm

To report search terms entered by the contact, use `trackSearchTerm` method.

###### Java
```java
Emarsys.getPredict().trackSearchTerm(String searchTerm)
```

###### Kotlin
```kotlin
Emarsys.predict.trackSearchTerm(searchTerm: String)
```

#### 4.7 trackTag

To track custom tags, use the `trackTag` method, where, the `eventName` parameter is required, but the `attributes` is optional.

###### Java
```java
Emarsys.getPredict().trackTag(String eventName, Map<String,String> attributes);
```

###### Kotlin
```kotlin
Emarsys.predict.trackTag(eventName: String, attributes: Map<String,String>?)
```

#### 4.8 recommendProducts

With the Emarsys SDK you can ask for `product recommendations` based on different recommendation `logics`.

> __`Note`__
>  
> `recommendProducts` __is also going to track__ the `value` attached to the `logic` on the backend, so no additional tracking needed when using recommendations!

##### 4.8.1 recommendationLogic

This is a required parameter of the `recommendProducts` method.

 The currently supported logics are:
 
* `SEARCH` - based on `searchTerm`
* `CART` - based on `cartItems`
* `RELATED` - based on `itemViewId`
* `CATEGORY` - based on `categoryPath`
* `ALSO_BOUGHT` - based on `itemViewId`
* `POPULAR` - based on `categoryPath`
* `PERSONAL` - based on current browsing and activity
* `HOME` - based on most recent browsing behaviour

> __`Note`__
>  
> For more information of the recommender logics, please visit [the official documentation].(https://help.emarsys.com/hc/en-us/articles/115004662189-Web-Recommender-logics "The Official Documentation")


You can pass the values to the chosen recommendation logic, but if you leave it empty, the SDK handles it and uses the last tracked values.

##### 4.8.2 recommendationFilters

This is an optional parameter of the `recommendProducts` method.

You can filter `product recommendations` with the SDK by building `RecommendationFilters`. 
There are two types of filters: `Exclude` or `Include`.

In every case there are four types of comparators you can use to compare your chosen field to expectationValue:

* `isValue` - checking if the `field` is matching the `value`
* `inValues` - any of the `values` has a match with the `field`
* `hasValue` - One of the `field` values is equal to `expectation value` (applicable only to [fields containing multiple values](https://help.emarsys.com/hc/en-us/articles/360010573974-csv-guidelines#field-with-multiple-values))
* `overlapsValues` - One or more of the `field` values are found in `expectation values` (applicable only to [fields containing multiple values](https://help.emarsys.com/hc/en-us/articles/360010573974-csv-guidelines#field-with-multiple-values))

 For further information please check the [predict documentation](https://dev.emarsys.com/v2/web-extend-command-reference/web-extend-exclude "Documentation of Exclude feature").
 
##### 4.8.3 limit

This is an optional parameter of the `recommendProducts` method.

You can limit the number of recommended `products` received by defining a limit. 
This is an optional parameter, by default its value is `5`.


##### 4.8.4 resultListener

This is a required parameter of the `recommendProducts` method.

The SDK is going to retrieve recommended `products` via it's `resultListener`

###### Java
```java
RecommendationFilter filter = RecommendationFilter.exclude("category").isValue("SHIRT");
List<RecommendationFilter> filters = new ArrayList();
filters.add(filter);

Emarsys.getPredict().recommendProducts(RecommendationLogic.category(), filters, new ResultListener<Try<List<Product>>>() {
    @Override
    public void onResult(@NonNull Try<List<Product>> result) {
        if (result.getResult() != null) {
            List<Product> recommendedProducts = result.getResult();
        }
        
        if (result.getErrorCause() != null) {
            Throwable cause = result.getErrorCause();
            Log.e(TAG, "Error happened: " + cause.getMessage());
        }
    }
});
```

###### Kotlin
```kotlin
val filter = RecommendationFilter.exclude("category").isValue("SHIRT")
Emarsys.predict.recommendProducts(RecommendationLogic.category(), listOf(filter)){
    it.result?.let { result ->
        val recommendedProducts = result.result
    }
    it.errorCause?.let { cause ->
        Log.e(TAG, "Error happened: ${cause.message}")
     }
}
```
##### 4.8.5 availabilityZones

This is an optional parameter of the `recommendProducts` method.

You can presonalize the recommendation further by setting the `availabilityZones` parameter of the recommendation, to only recommend the locally available products.

For more information please check the [Emarsys Predict documentation](https://help.emarsys.com/hc/en-us/articles/115004667229-End-user-guides-Web-Recommender-for-localized-websites#using-availability-zones "Emarsys Predict documentation")

#### 4.9 trackRecommendationClick

The Emarsys SDK doesn't track automatically __recommendationClicks__, so you have to call __manually__ `trackRecommendationClick` when an interaction happens with any of the recommended `products`.


###### Java
```java
Emarsys.getPredict().trackRecommendationClick(Product clickedProduct);
```

###### Kotlin
```kotlin
Emarsys.predict.trackRecommendationClick(clickedProduct: Product)
```

#### 4.10 variants

Variants are used by the `HOME` and `PERSONAL` logic types. By adding a list of Strings used as suffixes to logic names, recommendations are grouped by the variants provided.

### 5. DeepLink

> __`Note`__
>  
> Please check our DeepLink [page](https://github.com/emartech/android-emarsys-sdk/wiki/DeepLink "DeepLink") for more information.

#### 5.1 Handle DeepLink tracking
The Emarsys SDK automatically tracks email link clicks that open the application directly in most use cases, with only one exception: manual tracking is needed when your Activity has onNewIntent overridden. In that case, you can track the deep link using the `trackDeepLink` method like below:

###### Java
```java
@Override
protected void onNewIntent(Intent intent) {
    super.onNewIntent(intent);
    Emarsys.trackDeepLink(this, intent, new CompletionListener(){
    
    	 @Override
         public void onCompleted(@Nullable Throwable errorCause) {
         ...               
         }
    );
    }
}
```

###### Kotlin
```kotlin
override fun onNewIntent(intent:Intent) {
    super.onNewIntent(intent)
    Emarsys.trackDeepLink(this, intent) {throwable -> ...}
}
```
### 6. ApplicationCode and merchantId change
Emarsys SDK provides a solution for applicationCode and merchantId change in a convenient way without restarting the SDK. Please check our Config [page](https://github.com/emartech/android-emarsys-sdk/wiki/Config "Config") for more information.


### 7. Inbox

### 7.1 Device Centric Inbox
> __`To Be Deprecated`__
> Please be aware that the Device Centric Inbox feature is planned to be deprecated soon therefore it should not be included in any SDK integration.

#### 7.1.1 fetchNotifications
In order to receive the inbox content, you can use the `fetchNotifications` method.

###### Java
```java
Emarsys.getInbox().fetchNotifications(new ResultListener<Try<NotificationInboxStatus>>() {
    @Override
    public void onResult(@NonNull
    Try<NotificationInboxStatus> result) {
        if (result.getResult() != null) {
            NotificationInboxStatus inboxStatus = result.getResult();
            Log.i(TAG, "Badge count: " + inboxStatus.badgeCount);
        }
        if (result.getErrorCause() != null) {
            Throwable cause = result.getErrorCause();
            Log.e(TAG, "Error happened: " + cause.getMessage());
        }
    }
});
```

###### Kotlin
```kotlin 
    Emarsys.inbox.fetchNotifications { result ->
        result.result?.let { inboxStatus ->
            Log.i(TAG, "Badge count: ${inboxStatus.badgeCount}")
        }
        result.errorCause?.let {
            Log.e(TAG, "Error happened: ${it.message}")
        }
    }
```

#### 7.1.2 resetBadgeCount

When your user opened the application inbox, you might want to reset the unread count (badge). To do so, you can use the `resetBadgeCount` method with an optional [CompletionListener](#12-completionlistener).

###### Java
```java
Emarsys.getInbox().resetBadgeCount(CompletionListener completionListener);
```

###### Kotlin
```kotlin
Emarsys.inbox.resetBadgeCount(completionListener: CompletionListener? = null)
```

#### 7.1.3 trackNotificationOpen

To track the notification opens in inbox, use the following `trackNotificationOpen` method, where the `notification` that is being viewed is required, but the [CompletionListener](#12-completionlistener) is optional.

###### Java
```java
Emarsys.getInbox().trackNotificationOpen(Notification notification, CompletionListener completionListener);
```

###### Kotlin
```kotlin
Emarsys.inbox.trackNotificationOpen(notification: Notification, completionListener: CompletionListener? = null)
```

### 7.2 MessageInbox

User centric inbox solution.
Emarsys SDK provides a `Message` named model class to make `MessageInbox` information easily accessible.

###### Kotlin
```kotlin
data class Message(
        val id: String,
        val campaignId: String,
        val collapseId: String?,
        val title: String,
        val body: String,
        val imageUrl: String?,
        val receivedAt: Long,
        val updatedAt: Long?,
        val expiresAt: Long?,
        val tags: List<String>?,
        val properties: Map<String, String>?,
        val actions: List<ActionModel>?
)
```
The following action types are supported: 
* App event action
###### Kotlin
```kotlin
data class AppEventActionModel(
    val id: String,
    val title: String,
    val type: String
    val name: String,
    val payload: Map<String, Any>?
)
```
* Custom event action
###### Kotlin
```kotlin
data class CustomEventActionModel(
    val id: String,
    val title: String,
    val type: String,
    val name: String,
    val payload: Map<String, Any>?
)
```
* Open External URL action
###### Kotlin
```kotlin
data class OpenExternalUrlActionModel(
    val id: String,
    val title: String,
    val type: String,
    val url: URL
)
```

The description of the supported actions are available [here](https://github.com/emartech/android-emarsys-sdk/wiki/Actions).

#### 7.2.1 fetchMessages
In order to receive the messageInbox content, you can use the `fetchMessages` method.
###### Java
```java
Emarsys.getMessageInbox().fetchMessages(result -> {
    if (result.getResult() != null) {
        InboxResult inboxResult = result.getResult();
        Log.i(TAG, "Inbox result: " + inboxResult.toString());
    }
    if (result.getErrorCause() != null) {
        Throwable cause = result.getErrorCause();
        Log.e(TAG, "Error happened: " + cause.getMessage());
    }
});
```
###### Kotlin
```kotlin
Emarsys.messageInbox.fetchMessages {
    it.result?.let { notificationStatus ->
        notificationStatus.messages.forEach { notification ->
            Log.i(TAG, "Messages: ${notification.title}")
        }
    }
    it.errorCause?.let { cause ->
        Log.e("Error fetching messages: ${cause.message}")
    }
}
```

#### 7.2.2 addTag
To label a message with a tag, you can use `addTag` method. (for example: "READ", "SEEN" etc)
###### Java
```java
Emarsys.getMessageInbox().addTag(String tag, String messageId, CompletionListener completionListener);
```
###### Kotlin
```kotlin
Emarsys.messageInbox.addTag(tag: String, message: String, completionListener: CompletionListener? = null);
```

#### 7.2.3 removeTag
To remove a label from a message, you can use `removeTag` method.
###### Java
```java
Emarsys.getMessageInbox().removeTag(String tag, String messageId, CompletionListener completionListener? = null);
```
###### Kotlin
```kotlin
Emarsys.messageInbox.removeTag(tag: String, message: String, completionListener: CompletionListener);
```


### 8. Geofence

### PILOT VERSION
 
> `Note` The Geofence feature is still in pilot phase, please only use it if you have a pilot service order in place! If you would like to use the feature please contact your CSM @ Emarsys.


Geofence makes it available to trigger certain actions based on the users location. When the user enters a predefined region 
(represented by latitude, longitude and radius) EmarsysSDK fires a customEvent which can trigger an action, for example a push notification. 
This requires permission for background locations from the user.

> `Note`
>
> Based on our experiences so far, the accuracy of geofencing is inconsistent and can be different based on device types and the environment of usage.
> We recommend to use at least 100m of radius, to ensure that the triggers happen.
> Based on the Android documentation only 100 geofences/app can be used, so please be aware that our current geofencing solution only works well when there are no other geofencing solution used by the application.


### Requirements
For the location permissions the applications AndroidManifest.xml must be extended with the following permissions:
```xml
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```
Make sure that your app is requesting the required permissions from the user. 

#### 8.1 enable
The `enable` method is responsible for the activation of this feature

###### Java
```java
Emarsys.getGeofence().enable(CompletionListener completionListener);
```
###### Kotlin
```kotlin
Emarsys.geofence.enable(completionListener: CompletionListener? = null)
```

#### 8.2 disable
The `disable` method is responsible for disabling this feature

###### Java
```java
Emarsys.getGeofence().disable();
```
###### Kotlin
```kotlin
Emarsys.geofence.disable()
```

#### 8.3 isEnabled
The `isEnabled` method returns if the geofencing is currently enabled or not

###### Java
```java
Emarsys.getGeofence().isEnabled();
```
###### Kotlin
```kotlin
Emarsys.geofence.isEnabled()
```

#### 8.4 setEventHandler
In order to react to an event triggered by a geofence, you can register for it using the `setEventHandler` method.
The eventHandler is a callback for a Geofence event.
###### Java
```java
Emarsys.getGeofence().setGeofenceEventHandler(EventHandler geofenceEventHandler);
```

###### Kotlin
```kotlin
Emarsys.geofence.geofenceEventHandler(geofenceEventHandler: EventHandler)
```
#### 8.5 initialEnterTriggerEnabled
When `initialEnterTriggerEnabled` is `true`, Emarsys SDK will trigger all the affected geofences with Enter type triggers at the moment when the geofence is enabled if the device is already inside that geofence. By default this value is set to `false`.
###### Java
```java
Emarsys.getGeofence().setInitialEnterTriggerEnabled(true);
```

###### Kotlin
```kotlin
Emarsys.geofence.initialEnterTriggerEnabled = true
```

### 9. Testing
The SDK supports [Espresso Idling Resources](https://developer.android.com/training/testing/espresso/idling-resource).

Register the `EmarsysIdlingResources` class to the IdlingRegistry before running UI tests.

```kotlin
  IdlingRegistry.getInstance().register(EmarsysIdlingResources.countingIdlingResource)
``` 

Then use the following code sample to unregister it after running the tests

```kotlin
  IdlingRegistry.getInstance().unregister(EmarsysIdlingResources.countingIdlingResource)
```  

### 10. On Event Action

Emarsys SDK supports a new way of creating actions in the applications by [tracking a customEvent](https://github.com/emartech/android-emarsys-sdk/wiki#15-trackcustomevent "Track custom event"), this trigger happens in a `silent way`, no in-app or push is needed. All of the action types known from rich push messages are supported.

For this to work an eventHandler should be set up in the SDK.

#### 10.1 setOnEventActionEventHandler

###### Java
```java
Emarsys.getOnEventAction().setOnEventActionEventHandler(EventHandler eventHandler);
```
###### Kotlin
```kotlin
Emarsys.onEventAction.onEventActionEventHandler(eventHandler: EventHandler)
```