Blueshift uses few external libraries inside the SDK.

You may find troubles integrating the SDK if you have same library included in your project with a different version. You could always exclude them and use your version instead.

Here is a sample code for excluding the `play-services-ads` library.

```java
compile('com.blueshift:android-sdk:1.0.0') {
    exclude group: 'com.google.android.gms', module: 'play-services-ads'
}
```

Following are the dependencies we have in the Blueshift SDK

```java
'com.android.support:appcompat-v7:25.1.0'
'com.google.android.gms:play-services-ads:10.2.0'
'com.google.code.gson:gson:2.6.1'
'org.jetbrains:annotations:13.0'
```

To know the exact version of the libraries, please visit `dependencies` section of our [build.gradle](https://github.com/blueshift-labs/Blueshift-Android-SDK/blob/master/android-sdk/build.gradle#L55) file.