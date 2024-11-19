
### Automatically tracked by the SDK

#### Emarsys does not identify or link users across customer databases and apps using parameters tracked by the SDK, or otherwise.

*   Refresh contact token
    *   refreshToken  - String
*   Anonymous contact creation
*   DeviceInfo
    *   platform - String
    *   applicationVersion - String
    *   deviceModel - String
    *   osVersion - String
    *   sdkVersion - String
    *   language - String
    *   timezone - String
    *   notificationSettings - Dictionary<String, Any>
    *   hwid - String
    *   applicationId - String
    *   channelSettings - Dictionary<String, Any>
*   Events
    *   AppStart
    *   SessionStart
    *   SessionEnd
    *   Geofence enter (requires pilot agreement)
    *   push: open and action button click events
    *   in-app: view and action button click events
    *   trackDeepLink events but only in case your Activity has no onNewIntent overridden
*   With every event tracking:
    *   Clicks - Array<Click>
        *   campaignId - String
        *   buttonId - String
        *   Timestamp - String
    *   viewedMessages - Array<Message>
        *   campaignId - String
        *   Timestamp - String
*   With every in-app message
    *   viewIds - Array<String> 
    *   Clicks - Array<Click>
        *   campaignId - String
        *   buttonId - String
        *   Timestamp - String

### Tracked manually by customer:

*   Contact identification
    *   Anonymous - false
    *   contactFieldId - Number
    *   contactFieldValue - String
*   Set push token
    *   pushToken - String
*   Events
    *   dnd(Do not disturb) - Boolean
    *   Events - Array<Event>
        *   Type - String
        *   Name - String
        *   Timestamp - String
        *   Attributes - Map<Any<String, String>>
*   Inline in-apps
    *   /v3​/apps​/:app_code​/messages​/:message_id
    *   Signature - String
    *   Lang - String 
    *   Expires - Number
*   With every call:
    *   X-Client-Id - String
    *   X-Contact-Token - String (on event endpoints)
    *   X-Client-State - String
    *   X-Request-Order - string
*   Predict
    *   predict_item_category_view
        *   category path <String>
    *   predict_item_view
        *   itemId <String>
    *   predict_cart
        *   cartItems <Array<CartItem>>
            *   itemId <String>
            *   Price <double>
            *   Quantity <double>
    *   predict_search_term
        *   searchTerm <String>
    *   predict_purchase
        *   orderId <String>
        *   Items <Array<CartItem>>
            *   itemId <String>
            *   Price <double>
            *   Quantity <double>
    *   predict_tag
        *   tag <String>
    *   predict_item_view
        *   product <Product>
            *   productId <String>
            *   title <String>
            *   linkUrl <String>
            *   customFields <String, Any>
            *   feature <String>
            *   cohort <String>
            *   imageUrl <String>
            *   zoomImageUrl <String>
            *   categoryPath <String>
            *   available <String>
            *   productDescription <String>
            *   price <Int>
            *   msrp <Int>
            *   album <String>
            *   actor <String>
            *   artist <String>
            *   author <String>
            *   brand <String>
            *   year <Int>