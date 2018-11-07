You can directly use FirebaseZ functions with:
```
MainActivity extends AappZ {...}
```
Don't forget permissions on AndroidManifest.xml
```
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WAKE_LOCK" />
```

Add Google services plugin and the google-services.json file. Modify your build.gradle files to use the plugin.
```
buildscript {
  dependencies {
    // Add this line
    classpath 'com.google.gms:google-services:4.0.1'
  }
}
```
And add to App-level build.gradle (<project>/<app-module>/build.gradle):
```
dependencies {
  // Add this line
  implementation 'com.google.firebase:firebase-core:16.0.5'
}
...
// Add to the bottom of the file
apply plugin: 'com.google.gms.google-services'
```

***

### firebaseLog(String type, String log)
```
public void firebaseLog(String type, String log) {
        Bundle bundle = new Bundle();
        bundle.putString(FirebaseAnalytics.Param.CONTENT_TYPE, type);
        bundle.putString(FirebaseAnalytics.Param.ITEM_ID, log);
        bundle.putString(FirebaseAnalytics.Param.ITEM_NAME, log);
        mFirebaseAnalytics.logEvent(FirebaseAnalytics.Event.SELECT_CONTENT, bundle);
    }
```
### firebaseLog(String event, String type, String log)
```
public void firebaseLog(String event, String type, String log) {
        Bundle bundle = new Bundle();
        bundle.putString(FirebaseAnalytics.Param.CONTENT_TYPE, type);
        bundle.putString(FirebaseAnalytics.Param.ITEM_ID, log);
        bundle.putString(FirebaseAnalytics.Param.ITEM_NAME, log);
        mFirebaseAnalytics.logEvent(event, bundle);
    }
```
### firebaseScreen()
```
public void firebaseScreen() {
        mFirebaseAnalytics.setCurrentScreen(this, getClass().getSimpleName(), null);
    }
```
### firebaseProperty(String property, String type)
```
public void firebaseProperty(String property, String type) {
        mFirebaseAnalytics.setUserProperty(property, type);
    }
```