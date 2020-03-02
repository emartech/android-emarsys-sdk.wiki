#### Contents
- [1. First steps](#1-first-steps)
    - [1.1 Initialization](#11-initialization)
    - [1.2 Completion Listener](#12-completionlistener)
    - [1.3 setContact](#13-setcontact)
    - [1.4 clearContact](#14-clearcontact)
    - [1.5 trackCustomEvent](#15-trackcustomevent)
- [2. Push](#2-push)
    - [2.1 setPushToken](#21-setpushtoken)
    - [2.2 clearPushToken](#22-clearpushtoken)
    - [2.3 trackMessageOpen](#23-trackmessageopen)
    - [2.4 setNotificationEventHandler](#24-setnotificationeventhandler)
    - [2.5 setSilentMessageEventHandler](#25-setsilentmessageeventhandler)
- [3. Inbox](#3-inbox)
    - [3.1 fetchNotifications](#31-fetchnotifications)
    - [3.2 resetBadgeCount](#32-resetbadgecount)
    - [3.3 trackNotificationOpen](#33-tracknotificationopen)
- [4. InApp](#4-inapp)
    - [4.1 pause](#41-pause)
    - [4.2 resume](#42-resume)
    - [4.3 setEventHandler](#43-seteventhandler)
- [5. Predict](#5-predict)
    - [5.1 Initialization](#51-initialization)
    - [5.2 trackCart](#52-trackcart)
    - [5.3 trackPurchase](#53-trackpurchase)
    - [5.4 trackItemView](#54-trackitemview)
    - [5.5 trackCategoryView](#55-trackcategoryview)
    - [5.6 trackSearchTerm](#56-tracksearchterm)
    - [5.7 trackTag](#57-tracktag)
    - [5.8 recommendProducts](#58-recommendproducts)
        - [5.8.1 recommendationLogic](#581-recommendationlogic)
        - [5.8.2 recommendationFilters](#582-recommendationfilters)
        - [5.8.3 limit](#583-limit)
        - [5.8.4 resultListener](#584-resultlistener)
    - [5.9 trackRecommendationClick](#59-trackrecommendationclick)
    - [5.10 variants](#510-variants)
- [6. DeepLink](#6-deeplink)
    - [6.1 Handle DeepLink tracking](#61-handle-deeplink-tracking)
- [7. ApplicationCode and merchantId change](#7-ApplicationCode-and-merchantId-change)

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
After application setup is finished, you can use `setContact` method to identify the user with a `contactFieldValue`. Without `setContact` all events will be tracked as anonymous usage. Please note that `contactFieldValue` parameter is required, but the [CompletionListener](#32-completionlistener) is optional.

###### Java
```java
Emarsys.setContact(String contactFieldValue, CompletionListener completionListener);
```
###### Kotlin
```kotlin
Emarsys.setContact(contactFieldValue: String, completionListener: CompletionListener? = null)
```

#### 1.4 clearContact
When the user signs out, we should use the `clearContact` method with the [CompletionListener](#12-completionlistener) which is optional. The method is going to automatically log in an anonymous user instead of the one leaving.
> __`Note`__
>  
> No need to call `clearContact` every time, even if the user isn't logged in. Just make sure it is called when the user logs out of the application.

###### Java
```java
Emarsys.clearContact(CompletionListener completionListener);
```

###### Kotlin
```kotlin
Emarsys.clearContact(completionListener: CompletionListener? = null)
```

#### 1.5 trackCustomEvent
If you want to track custom events, the `trackCustomEvent` method should be used, where the `eventName` parameter is required, but the `attributes` and the [CompletionListener](#12-completionlistener) are optional.

###### Java
```java
Emarsys.trackCustomEvent(String eventName, Map<String,String> attributes, CompletionListener completionListener);
```
###### Kotlin
```kotlin
Emarsys.trackCustomEvent(eventName: String, attributes: Map<String, String>?, completionListener: CompletionListener? = null)
```

### 2. Push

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

#### 2.2 clearPushToken
If you want to remove `pushToken` for the Contact, please use `clearPushToken()` method where [CompletionListener](#12-completionlistener) parameter is optional.

> __`Note`__
>  
> To use `clearPushToken` you have to disable the automatic setPushTokenHandling, using `disableAutomaticPushTokenSending` during the setup or the SDK is going to eventually set a new push token automatically.
> Please consider that in this case you have to set the push token manually, like in the [MyMessagingService example](https://github.com/emartech/android-emarsys-sdk#22-firebase "MyMessagingService").

###### Java
```java
Emarsys.getPush().removePushToken(CompletionListener completionListener);
```

###### Kotlin
```kotlin
Emarsys.push.removePushToken(completionListener: CompletionListener? = null)
```

#### 2.3 trackMessageOpen
The Emarsys SDK automatically handles whether the push messages have been opened, however, if you want to track it manually the `trackMessageOpen` method should be used, where the `intent` parameter is required but the [CompletionListener](#12-completionlistener) is optional.

###### Java
```java
Emarsys.getPush().trackMessageOpen(Intent intent, CompletionListener completionListener);
```

###### Kotlin
```kotlin
Emarsys.push.trackMessageOpen(intent: Intent, completionListener: CompletionListener? = null)
```


#### 2.4 setNotificationEventHandler
In order to react to an event, triggered by a push notification message, you can register for it using the setNotificationEventHandler method.

###### Java
```java
Emarsys.getPush().setNotificationEventHandler(EventHandler notificationEventHandler);
```

###### Kotlin
```kotlin
Emarsys.push.notificationEventHandler(notificationEventHandler: EventHandler)
```


#### 2.5 setSilentMessageEventHandler
In order to react to an event triggered from the silent message, you can register for it using the `setSilentMessageEventHandler` method.
The eventHandler is a callback for silent message event.


###### Java
```java
Emarsys.getPush().setSilentMessageEventHandler(EventHandler silentMessageEventHandler);
```

###### Kotlin
```kotlin
Emarsys.push.silentMessageHandler(silentMessageEventHandler: EventHandler)
```

### 3. Inbox
> __`Under Development`__
> Please be aware that the Inbox feature is under development and therefore should not be included in any SDK integration at present. If you are interested in using this feature, please contact István Szabó, PM of SDK @ Emarsys.

#### 3.1 fetchNotifications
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

#### 3.2 resetBadgeCount

When your user opened the application inbox, you might want to reset the unread count (badge). To do so, you can use the `resetBadgeCount` method with an optional [CompletionListener](#12-completionlistener).

###### Java
```java
Emarsys.getInbox().resetBadgeCount(CompletionListener completionListener);
```

###### Kotlin
```kotlin
Emarsys.inbox.resetBadgeCount(completionListener: CompletionListener? = null)
```

#### 3.3 trackNotificationOpen

To track the notification opens in inbox, use the following `trackNotificationOpen` method, where the `notification` that is being viewed is required, but the [CompletionListener](#12-completionlistener) is optional.

###### Java
```java
Emarsys.getInbox().trackNotificationOpen(Notification notification, CompletionListener completionListener);
```

###### Kotlin
```kotlin
Emarsys.inbox.trackNotificationOpen(notification: Notification, completionListener: CompletionListener? = null)
```

### 4. InApp
#### 4.1 pause
When a critical activity starts and should not be interrupted by InApp, use `pause` to pause InApp messages.

###### Java
```java
Emarsys.getInApp().pause();
```

###### Kotlin
```kotlin
Emarsys.inApp.pause()
```

#### 4.2 resume

In order to show inApp messages after being paused, use the `resume` method.

###### Java
```java
Emarsys.getInApp().resume();
```

###### Kotlin
```kotlin
Emarsys.inApp.resume()
```

#### 4.3 setEventHandler

In order to react to an event, triggered from the InApp message, you can register for it using the `setEventHandler` method.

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

### 5. Predict

### PILOT VERSION
> __`Note`__
> The Predict feature is still in pilot phase, please only use if you have a pilot agreement contract in place! If you need help with piloting, please contact István Szabó, PM of SDK @ Emarsys.

We won't go into the details to introduce how Predict works, and what its capabilities are, rather we aim to explain the mapping between the Predict commands and our interface.
Please visit Predict's [documentation](https://dev.emarsys.com/v2/web-extend-command-reference "Predict documentation") for more information.

#### 5.1 Initialization
To use the Predict functionality you have to setup your `merchantId` during the initialization of the SDK.
In order to track Predict events, you can use the methods available on our Predict interface.


#### 5.2 trackCart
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

#### 5.3 trackPurchase

To report a purchase event, you should call `trackPurchase` with the items purchased and with an `orderId`.

###### Java
```java
Emarsys.getPredict().trackPurchase(String orderId, List<CartItem> items);
```

###### Kotlin
```kotlin
Emarsys.predict.trackPurchase(orderId: String, items: List<CartItem>)
```

#### 5.4 trackItemView

If an item was viewed, use the `trackItemView` method with an `itemId` as required parameter.

###### Java
```java
Emarsys.getPredict().trackItemView(String itemId);
```

###### Kotlin
```kotlin
Emarsys.predict.trackItemView(itemId: String)
```

#### 5.5 trackCategoryView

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

#### 5.6 trackSearchTerm

To report search terms entered by the contact, use `trackSearchTerm` method.

###### Java
```java
Emarsys.getPredict().trackSearchTerm(String searchTerm)
```

###### Kotlin
```kotlin
Emarsys.predict.trackSearchTerm(searchTerm: String)
```

#### 5.7 trackTag

To track custom tags, use the `trackTag` method, where, the `eventName` parameter is required, but the `attributes` is optional.

###### Java
```java
Emarsys.getPredict().trackTag(String eventName, Map<String,String> attributes);
```

###### Kotlin
```kotlin
Emarsys.predict.trackTag(eventName: String, attributes: Map<String,String>?)
```

#### 5.8 recommendProducts

With the Emarsys SDK you can ask for `product recommendations` based on different recommendation `logics`.

> __`Note`__
>  
> `recommendProducts` __is also going to track__ the `value` attached to the `logic` on the backend, so no additional tracking needed when using recommendations!

##### 5.8.1 recommendationLogic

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

##### 5.8.2 recommendationFilters

This is an optional parameter of the `recommendProducts` method.

You can filter `product recommendations` with the SDK by building `RecommendationFilters`. 
There are two types of filters: `Exclude` or `Include`.

In every case there are four types of comparators you can use to compare your chosen field to expectationValue:

* `isValue` - checking if the `field` is matching the `value`
* `inValues` - any of the `values` has a match with the `field`
* `hasValue` - One of the `field` values is equal to `expectation value` (applicable only to [fields containing multiple values](https://help.emarsys.com/hc/en-us/articles/360010573974-csv-guidelines#field-with-multiple-values))
* `overlapsValues` - One or more of the `field` values are found in `expectation values` (applicable only to [fields containing multiple values](https://help.emarsys.com/hc/en-us/articles/360010573974-csv-guidelines#field-with-multiple-values))

 For further information please check the [predict documentation](https://dev.emarsys.com/v2/web-extend-command-reference/web-extend-exclude "Documentation of Exclude feature").
 
##### 5.8.3 limit

This is an optional parameter of the `recommendProducts` method.

You can limit the number of recommended `products` received by defining a limit. 
This is an optional parameter, by default its value is `5`.


##### 5.8.4 resultListener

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

#### 5.9 trackRecommendationClick

The Emarsys SDK doesn't track automatically __recommendationClicks__, so you have to call __manually__ `trackRecommendationClick` when an interaction happens with any of the recommended `products`.


###### Java
```java
Emarsys.getPredict().trackRecommendationClick(Product clickedProduct);
```

###### Kotlin
```kotlin
Emarsys.predict.trackRecommendationClick(clickedProduct: Product)
```

#### 5.10 variants

Variants are used by the `HOME` and `PERSONAL` logic types. By adding a list of Strings used as suffixes to logic names, recommendations are grouped by the variants provided.

### 6. DeepLink

> __`Note`__
>  
> Please check our DeepLink [page](https://github.com/emartech/android-emarsys-sdk/wiki/DeepLink "DeepLink") for more information.

#### 6.1 Handle DeepLink tracking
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
```

###### Kotlin
```kotlin
override fun onNewIntent(intent:Intent) {
    super.onNewIntent(intent)
    Emarsys.trackDeepLink(this, intent) {throwable -> ...}
}
```
### 7. ApplicationCode and merchantId change
Emarsys SDK provides a solution for applicationCode and merchantId change in a convenient way without restarting the SDK. Please check our Config [page](https://github.com/emartech/android-emarsys-sdk/wiki/Config "Config") for more information.