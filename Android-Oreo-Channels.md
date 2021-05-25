#### Contents

- [What are Notification Channels?](#what-are-notification-channels)
- [Notification Channel priorities](#notification-channel-priorities)
- [Setting up Notification Channels](#setting-up-notification-channels)
   - [Channel ID and Channel Name](#channel-id-and-channel-name)
- [Sending out a push message through Notification Channels](#sending-out-a-push-message-through-notification-channels)

### What are Notification Channels?

Coming with Android Oreo, Notification Channels provide you with the ability to group the notifications that your application sends into manageable groups. Once your notifications are in these channels, you no longer have input into their functionality — so it is up to the user to manage these channels.

See the following links for more information:

[Android Central - Notification Channels](https://developer.android.com/guide/topics/ui/notifiers/notifications#ManageChannels)

### Notification Channel priorities
#### Low

* When collapsed, only the title is shown in one line with the application name and creation date of the notification.
* Small image previews are not available in collapsed mode.
* When expanded, the notification looks like a regular expanded notification.
* Does not play notification sound.
* The notification's icon is not displayed in the status bar.
#### Medium

* Expanded and collapsed notifications look as usual.
* Does not play notification sound.
#### High

* Plays notification sound.
#### Urgent

* Displays a heads-up notification.
On Oreo, heads-up notifications are not set on a per notification basis, rather on a per channel basis. This means that if you post into a channel that has __Urgent__ importance, then that notification will display as a heads-up notification on Oreo devices. Keep in mind that the user can lower the importance of channels, so it is not guaranteed that your channel will remain in the __Urgent__ category.

### Setting up Notification Channels
Please follow the guide here if you want to use full potential of Android Oreo’s Notification Channels.

* Create a Notification Channel(s) within your app. 
  * For an example on how to create notification channels in your application follow our [Sample application's implementation.](https://github.com/emartech/android-emarsys-sdk/blob/master/sample/src/main/java/com/emarsys/sample/SampleApplication.kt#L54)
* Assign a Channel ID and Channel Name to your channels.
* In your Emarsys account, go to __Campaigns > Mobile Engage > Apps__ and select the application you want to edit.
 
![Select the application you want to edit](images/oreo_channels_applications.png)
 
* On __General Settings__, under __Platforms__, click the edit icon to edit the Android Platform.

![Click edit icon](images/oreo_channels_platforms.png)

 
#### Channel ID and Channel Name
Set up the `channel ID` and `channel name` of your application.

> __`Note`__
>  
>  The channels specified here need to be present in the application already.
> 
> Also make sure that the `Channel name` in the Mobile Engage frontend is the same as the `channel ID` in the Notification Channel setup.

If you are using the Mobile Engage SDK default channel, the `channel ID` will be always `ems_me_default`.

> __`Note`__ 
> 
> In Emarsys SDK we removed the default channels, you have to create them for yourself!

If channels are not set, the app will not crash, but your __push message will not be delivered__ and you will find an error in your application logs similar to this one:

`No Channel found for pkg=com.emarsys.sample, channelId=null...`

![Select a channel](images/oreo_channels_channel_settings.png)

### Sending out a push message through Notification Channels
Once your channels are set up, you can select them in the push message interface on __Content Creation__ tab under Android while creating your push message, selectable by __Channel name:__

![Send push to correct channel](images/oreo_channels_select_channel.png)
