## Shared Hardware Id
> `Feature in progress!!`

> __`Note`__
>  
>  Shared Hardware Id is enabled from SDK version 2.12


## What is shared hardware id?
From 2.12.0 Emarsys SDK provides a solution to share the hardware identifier between your applications, that has Emarsys SDK integrated.

#### Required steps at integration
For this to work, some additional steps are required.

> The following modifications must be done in all of your applications. 

#### 1. Set your other application's packages in the Config 
Call `EmarsysConfig.Builder.sharedPackageNames(sharedPackageNames: List)` before the setup, where the `sharedPackageNames` is the list of the package names of your other applications.

#### 2. Add `provider` and `queries` tag in your AndroidManifest.xml
In your manifest file add the provider tag inside your application tag, and the queries tag inside the manifest tag. The content of these are listed below.



##### provider
```xml 
<provider
android:name="com.emarsys.provider.SharedHardwareIdContentProvider"
android:authorities="${applicationId}"
android:enabled="true"
android:exported="true"
android:grantUriPermissions="true" />
```
In the `<package android:name="APPLICATION_PACKAGE">` the APPLICATION_PACKAGE is your other application's package name.

##### queries
```xml 
<queries>
    <package android:name="APPLICATION_PACKAGE" />
</queries>
```
##### Java
```java
public class SampleApplication extends Application {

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
    .sharedPackageNames(<sharedPackageNames: List<String>>)
    .build();

    Emarsys.setup(config);
    }
}
```
##### Kotlin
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
    .sharedPackageNames(<sharedPackageNames: List<String>>)
    .build()

    Emarsys.setup(config)
    }
}
```