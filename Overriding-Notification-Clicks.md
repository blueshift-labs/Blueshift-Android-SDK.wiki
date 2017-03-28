If you have only one Activity in your app that holds different fragments for Product Details, Cart and Offer Display pages; It will be difficult to set Activities for deep linking (from notification) during initialisation. Following code demonstrates a way to handle this scenario. This helps you add additional data into the bundle, which helps you decide showing the appropriate fragment in the activity when launched.


1. Initialisation
```java
configuration.setProductPage(HomeActivity.class); // provide product activity class        
configuration.setCartPage(HomeActivity.class); // provide cart activity class        
configuration.setOfferDisplayPage(HomeActivity.class); // provide offers activity class
```

2. Create your Receiver
```java
public class MyActionReceiver extends RichPushActionReceiver {
	// Note: do not override onReceive

	@Override
    public void displayProductPage(Context context, Bundle bundle) {
    	if (bundle != null) {
    		// add desicion making keys
    		bundle.putString("fragment_name", "ProductFragment")
    	}

        super.displayProductPage(context, bundle);
    }
}

```
3. AndroidManifest.xml

```xml
// replace
    <receiver android:name="com.blueshift.rich_push.RichPushActionReceiver">
// with
    <receiver android:name="my.package.name.MyActionReceiver">
```

