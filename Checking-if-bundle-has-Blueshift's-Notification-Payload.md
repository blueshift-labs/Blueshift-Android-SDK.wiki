To check if the bundle has notification payload from Blueshift, the developer can use the following snippet in their MAIN activity.

You could use the code inside `onCreate()` or `onNewIntent()` - in case if your Activity is declared `singleInstance`


```java
import com.blueshift.rich_push.Message;

/* ... */

Bundle bundle = getIntent().getExtras();
Object message = bundle.getSerializable(RichPushConstants.EXTRA_MESSAGE);
if (message instanceof Message) {
    // we have Message object of Blueshift SDK in bundle
}
```