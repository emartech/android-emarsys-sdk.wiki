#### Contents
- [What are rich notifications?](#what-are-rich-notifications)
- [How to send Rich Notifications?](#how-to-send-rich-notifications)
- [How to implement the rich notifications feature?](#how-to-implement-the-rich-notifications-feature)
- [The JSON format for rich notifications](#the-json-format-for-rich-notifications)
- [Restrictions and limitations](#restrictions-and-limitations)
- [Images](#images)

### What are rich notifications?
Rich notifications enable you to send images within push messages. It is also possible to have a Title and a Body element of your message.

### How to send Rich Notifications?
Please consult the [Mobile Engage documentation](https://help.emarsys.com/hc/en-us/articles/115002899165-Mobile-Engage-advanced-features)

### How to implement the rich notifications feature?
When using the Emarsys SDK with Android, there is no additional modification needed to use rich notifications.

### The JSON format for rich notifications
By default, on Lollipop and earlier versions, if the title is missing, the SDK inserts the name of the application into the title. From Marshmellow version onwards, the name of the application is already displayed by default, so nothing is inserted in the title.

If customers do not want the application name as title, they can provide a title in the `ems_default_title` custom data field.

The payload has the following format:
```json
{
    "title":"Game Request",
    "body":"Bob wants to play poker",
    "image_url":"https://www.xxx.jpg" //if_we_want_an_image
}
```

> __`Note`__
>  
>  The image url must be https.

### Restrictions and limitations

The service has some limitations in its usage.
 
<table>
    <tr>
        <td rowspan="2">Mode</td>
        <td colspan="2">Type</td>
    </tr>
    <tr>
        <td>Text</td>
        <td>Image</td>
    </tr>
    <tr>
        <td>Notification panel collapsed</td>
        <td>Title is one line and it is truncated if too long.  <br/>Body is one line and it is truncated if too long.  <br/>Title length varies between 20 and 55 characters, based on screen density.  <br/>Title and body length varies between 20 and 55 characters, based on screen density.</td>
        <td>The small image preview is shown center-cropped. <br/> Title is one line and it is truncated if too long. <br/>Body is one line and it is truncated if too long. <br/>Title length varies between 20 and 55 characters, based on screen density. <br/>Title and body length varies between 20 and 55 characters, based on screen density.</td>
    </tr>
    <tr>
        <td>Notification panel expanded</td>
        <td>Title length varies between 20 and 55 characters, based on screen density. <br/> Body length varies between 200 and 700 characters, based on screen density.</td>
        <td>The image is shown in larger. The preview image disappears. <br/> Title is one line and it is truncated if too long. <br/>Body is one line and it is truncated if too long. <br/>Title length varies between 20 and 55 characters, based on screen density. <br/>Title and body length varies between 20 and 55 characters, based on screen density.</td>
    </tr>
    <tr>
        <td>Lockscreen</td>
        <td colspan="2">Expanded notifications are available from API level 16. Title length varies between 20 and 55 characters, based on screen density. Body length varies between 200 and 700 characters, based on screen density.</td>
    </tr>
    <tr>
        <td>Heads up</td>
        <td colspan="2">Heads-up notifications are not supported.
        </td>
    </tr>
</table>

### Images
Keep images between 800 and 1,038 px wide.

Always use landscape orientation, as rich push notifications on Android are cropped to something close to 16:9 (the exact ratio changes depending on the device).