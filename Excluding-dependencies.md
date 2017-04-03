Blueshift uses few external libraries inside the SDK.

You may find troubles integrating the SDK if you have same library included in your project with a different version. You could always exclude them and use your version instead.

Here is a sample code for excluding the `play-services-ads` library.

```java
compile('com.blueshift:android-sdk:1.0.0') {
    exclude group: 'com.google.android.gms', module: 'play-services-ads'
}
```