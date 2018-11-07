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