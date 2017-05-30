Given below is the structure of JSON payload accepted by the sdk for rendering notification.

```json
{
  "notification_type": "notification",
  "category": "promotion",
  "content_title": "Notification title",
  "content_text": "Notification content",
  "content_sub_text": "Notification content's subtext",
  "big_content_title": "Expanded notification's title",
  "big_content_summary_text": "Expanded notification's summary text",
  "image_url": "http://abc.jpg",
  "carousel_elements": [
    {
      "image_url": "http://abc.jpg",
      "action": "ACTION_OPEN_APP",
      "deep_link_url": "http://app.com/deeplink",
      "data": {
        "key1": "value1",
        "key2": "value2",
        "key3": "value3"
      }
    }
  ],
  "deep_link_url": "http://app.com/deeplink",
  "url": "URL used for promotion",
  "product_id": "1234567890",
  "sku": "abc123456",
  "mrp": "100",
  "price": "100",
  "data": {
    "key1": "value1",
    "key2": "value2",
    "key3": "value3"
  }
}
```

- `notification_type` (mandatory) : used for defining the type of notification. currently takes 3 values.

  - `notification` : represents default system notifications
  - `alert` : represents notification shown using alert dialogs
  - `custom_notification` : represents notifications with custom UI.

- `category` : used for determining the feature provided by the notification. Takes following values.

  - `silent_push` : push message to track uninstalls. sdk will skip this notification.

  - `buy` : displays notification with 2 action buttons.

    - View - deep link to product details page
    - Buy - deep link to cart page
  -  `view_cart` : displays notification with one action button. View Cart - deep link to cart page

  - `promotion` : displays notification with deep link to launcher activity (opens app).

  - `alert_box` : displays an alert box notification with 2 action buttons.

    - Open - deep link to launcher activity (opens app)
    - Dismiss - close the notification.
  - `alert_box_1_button` : displays an alert box notification with only dismiss button. clicking on dismiss will close the dialog.

  - `animated_carousel` : shows a carousel notification with animation.
  - `carousel` : shows a carousel notification with next/prev buttons to change pics.

> `buy`, `view_cart` and `promotion` uses `notification_type` => `notification`.

> `alert_box` and `alert_box_1_button` uses `notification_type` => `alert`.

> `animated_carousel` and `carousel` uses `notification_type` => `custom_notification`.
