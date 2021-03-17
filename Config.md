## What is Config?
Emarsys SDK now provides a solution for `applicationCode`, `contactFieldId` and `merchantId` change in a convenient way, without restarting the SDK.

> `Note`
>
> Please keep in mind, if any error occurs during the change process the involved feature will be turned off.

#### Use cases of applicationCode change

> `Note`
>
> When `changeApplicationCode` has been called, the SDK will log out the user and a `setContact(contactFieldValue)` must be called again with the correct `contactFieldValue`.


1. Turn on __Mobile Engage__ feature

   There was no `applicationCode` set in the SDK before and with `Config` it can be set from null to a valid code.

> __`Note`__
>
> In that case when the SDK was setup with null `applicationCode`, the developer is responsible to call `setPushToken` with the valid pushToken if it was received during when the SDK was in inactive state
   
2. Turn off __Mobile Engage__ feature

   Erase a previously set `applicationCode` and disable the feature by setting it to null.

3. Use a different `applicationCode`

   Change a previously set `applicationCode` to a new one. If there was a pushToken set, the SDK saves it, calls `clearPushToken` before executing the `applicationCode` change and restore the original pushToken under the new `applicationCode`.   

4. Use a different `contactFieldId`

   Change a previously set `contactFieldId`, to use a different contactField for authentication.
   
#### Use cases of merchantId change
1. Turn on __Predict__ feature

   There was no `merchantId` set in the SDK before and with `Config` it can be set from null to a valid `merchantId`.
   
2. Turn off __Predict__ feature
    
   Erase a previously set `merchantId` and disable the feature by setting it to null.
   
3. Use a different `merchantId`

   Change a previously set `merchantId` to a new one.
   

#### changeApplicationCode

> `Note`
>
> If any error occurs during the change process the __Mobile Engage__ feature will be turned off.
###### Java
```java
Emarsys.getConfig().changeApplicationCode(String applicationCode);
```
###### Kotlin
```kotlin
Emarsys.config.changeApplicationCode(applicationCode: String?, completionListener: CompletionListener? = null)
```

`contactFieldId` could also be changed in the same pattern, by defining it as a method parameter.

###### Java
```java
Emarsys.getConfig().changeApplicationCode(String applicationCode, Int contactFieldId);
```
###### Kotlin
```kotlin
Emarsys.config.changeApplicationCode(applicationCode: String?, contactFieldId: Int, completionListener: CompletionListener? = null)
```

Errors can be handled inside an optional [CompletionListener](./home/#12-completionlistener) added to the method call.

#### changeMerchantId

###### Java
```java
Emarsys.getConfig().changeMerchantId(String merchantId);
```
###### Kotlin
```kotlin
Emarsys.config.changeMerchantId(merchantId: String?)
```

#### applicationCode

Provides what is the actual `applicationCode` set in the SDK.
###### Java
```java
Emarsys.getConfig().getApplicationCode();
```
###### Kotlin
```kotlin
Emarsys.config.applicationCode
```
#### merchantId

Provides what is the actual `merchantId` set in the SDK.
###### Java
```java
Emarsys.getConfig().getMerchantId();
```
###### Kotlin
```kotlin
Emarsys.config.merchantId
```

#### contactFieldId

Provides what is the actual `contactFieldId` set in the SDK.
###### Java
```java
Emarsys.getConfig().getContactFieldId();
```
###### Kotlin
```kotlin
Emarsys.config.contactFieldId
```

#### hardwareId

Provides what is the actual `hardwareId` used by the SDK.
###### Java
```java
Emarsys.getConfig().getHardwareId();
```
###### Kotlin
```kotlin
Emarsys.config.hardwareId
```

#### language

Provides what is the actual `language` of the application.
###### Java
```java
Emarsys.getConfig().getLanguage();
```
###### Kotlin
```kotlin
Emarsys.config.language
```
#### notificationSettings

Provides what is the actual `notificationSettings` set for the application.
###### Java
```java
Emarsys.getConfig().getNotificationSettings();
```
###### Kotlin
```kotlin
Emarsys.config.notificationSettings
```

#### automaticPushSendingEnabled

Provides if `automaticPushSendingEnabled` is enabled for the application.
###### Java
```java
Emarsys.getConfig().isAutomaticPushSendingEnabled();
```
###### Kotlin
```kotlin
Emarsys.config.automaticPushSendingEnabled
```

#### sdkVersion

Provides the `sdkVersion` of the application.
###### Java
```java
Emarsys.getConfig().getSdkVersion();
```
###### Kotlin
```kotlin
Emarsys.config.sdkVersion
```
