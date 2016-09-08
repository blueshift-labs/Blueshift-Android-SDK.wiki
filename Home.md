- todo: add a banner or a heading with logo.

## Blueshift-Android-SDK ##

- todo: the description about the sdk goes here


## Integration ##

### 1. Add as module ###
The sdk can be integrated into your application using simple steps.
  1. Clone this project into your machine
  2. Add this project as a library module

### 2. Using .AAR file ###
  1. Download the latest version of `blueshift-android-sdk` file from [here] (#)
  2. Add it into your `/libs` folder.
  3. Modify your `build.gradle` file to contain following code.

```xml
repositories {
    flatDir {
        dirs 'libs'
    }
}

dependencies {
    compile(name: 'blueshift-android-sdk', ext: 'aar')
}
```

### 3. From jCenter ###

// Todo: add the library in jCenter

## Event tracking ##

## Notifications ##