### ActivityZ
You can directly use any functions with:
```
MainActivity extends ActivityZ {...}
```
You can directly call any functions on ActionBarZ, ExceptionZ, IntentZ, LogZ, ToastZ, ViewZ.
```
setDefaultUncaughtException(MainActivity.class)
```
There's some static functions on DateZ, TextZ. You need add to call the library class before:
```
DateZ.getDatetime()
```

***

### ActionBarZ
* [setActionBar](https://github.com/fentonmartin/aappz/wiki/ActionBarZ#setactionbar)
* [setActionBar(boolean isMain)](https://github.com/fentonmartin/aappz/wiki/ActionBarZ#setactionbar)
* [setActionBarHide()](https://github.com/fentonmartin/aappz/wiki/ActionBarZ#setactionbarhide)
* [setActionBarFull()](https://github.com/fentonmartin/aappz/wiki/ActionBarZ#setactionbarfull)
* [setTitle(String title)](https://github.com/fentonmartin/aappz/wiki/ActionBarZ#settitlestring-title)
* [setSubtitle(String subtitle)](https://github.com/fentonmartin/aappz/wiki/ActionBarZ#setsubtitlestring-subtitle)

### ExceptionZ
* [setDefaultUncaughtException(Class activity)](https://github.com/fentonmartin/aappz/wiki/ExceptionZ#setdefaultuncaughtexceptionclass-activity)
* [getRootException(Throwable exception)](https://github.com/fentonmartin/aappz/wiki/ExceptionZ#getrootexceptionthrowable-exception)

### IntentZ
* [setActivity(Class activity)](https://github.com/fentonmartin/aappz/wiki/IntentZ#setactivityclass-activity)
* [setActivity(Class activity, int flag)](https://github.com/fentonmartin/aappz/wiki/IntentZ#setactivityclass-activity-int-flag)
* [setActivity(Class activity, boolean bool)](https://github.com/fentonmartin/aappz/wiki/IntentZ#setactivityclass-activity-boolean-bool)
* [setActivity(Class activity, String text)](https://github.com/fentonmartin/aappz/wiki/IntentZ#setactivityclass-activity-string-text)
* [setActivity(Class activity, Bundle bundle)](https://github.com/fentonmartin/aappz/wiki/IntentZ#setactivityclass-activity-bundle-bundle)
* [setActivityClear(Class activity)](https://github.com/fentonmartin/aappz/wiki/IntentZ#setactivityclearclass-activity)
* [setActivityEmail(String email, String subject)](https://github.com/fentonmartin/aappz/wiki/IntentZ#setactivityemailstring-email-string-subject)
* [setActivityMarket(int id)](https://github.com/fentonmartin/aappz/wiki/IntentZ#setactivitymarketint-id)
* [setActivityWebsite(String website)](https://github.com/fentonmartin/aappz/wiki/IntentZ#setactivitywebsitestring-website)

### LogZ
* [setLog(String log) ](https://github.com/fentonmartin/aappz/wiki/LogZ#setlogstring-log)
* [setLog(Activity activity, String log)](https://github.com/fentonmartin/aappz/wiki/LogZ#setlogactivity-activity-string-log)

### ToastZ
* [setToast(String message)](https://github.com/fentonmartin/aappz/wiki/ToastZ#settoaststring-message)
* [setToast(CharSequence message)](https://github.com/fentonmartin/aappz/wiki/ToastZ#settoastcharsequence-message)

### ViewZ
* [getValue(EditText editText)](https://github.com/fentonmartin/aappz/wiki/ViewZ#getvalueedittext-edittext)
* [getValueBoolean(EditText editText)](https://github.com/fentonmartin/aappz/wiki/ViewZ#getvaluebooleanedittext-edittext)
* [getValueInt(EditText editText)](https://github.com/fentonmartin/aappz/wiki/ViewZ#getvalueintedittext-edittext)
* [setViewEnabled(View view, boolean isEnabled)](https://github.com/fentonmartin/aappz/wiki/ViewZ#setviewenabledview-view-boolean-isenabled)
* [hideKeyboard(View view)](https://github.com/fentonmartin/aappz/wiki/ViewZ#hidekeyboardview-view)

***

### DateZ
* [getDatetime()](https://github.com/fentonmartin/aappz/wiki/DateZ#getdatetime)
* [getDatetime(String pattern)](https://github.com/fentonmartin/aappz/wiki/DateZ#getdatetimestring-pattern)
* [getDatetimeSimple()](https://github.com/fentonmartin/aappz/wiki/DateZ#getdatetimesimple)
* [getTimestamp()](https://github.com/fentonmartin/aappz/wiki/DateZ#gettimestamp)
* [getTimestampString()](https://github.com/fentonmartin/aappz/wiki/DateZ#gettimestampstring)
* [getTimestampTime(long timestamp)](https://github.com/fentonmartin/aappz/wiki/DateZ#gettimestamptimelong-timestamp)
* [getTimestampTime(String timestamp)](https://github.com/fentonmartin/aappz/wiki/DateZ#gettimestamptimestring-timestamp)
* [getTimestampTime(String pattern, long timestamp)](https://github.com/fentonmartin/aappz/wiki/DateZ#gettimestamptimestring-pattern-long-timestamp)
* [getTimestampTime(String pattern, String timestamp)](https://github.com/fentonmartin/aappz/wiki/DateZ#gettimestamptimestring-pattern-string-timestamp)

### TextZ
* [isEmailValid(String email)](https://github.com/fentonmartin/aappz/wiki/TextZ#isemailvalidstring-email)
* [isPasswordValid(String password, int min)](https://github.com/fentonmartin/aappz/wiki/TextZ#ispasswordvalidstring-password-int-min)
* [isTextMatch(String text1, String text2)](https://github.com/fentonmartin/aappz/wiki/TextZ#istextmatchstring-text1-string-text2)
* [isTextContain(String text, String contain)](https://github.com/fentonmartin/aappz/wiki/TextZ#istextcontainstring-text-string-contain)
* [getNumberClear(String number)](https://github.com/fentonmartin/aappz/wiki/TextZ#getnumberclearstring-number)
* [getNumberFormat(String number)](https://github.com/fentonmartin/aappz/wiki/TextZ#getnumberformatstring-number)
* [getNumberRandom()](https://github.com/fentonmartin/aappz/wiki/TextZ#getnumberrandom)
* [setFormatMoney(String number)](https://github.com/fentonmartin/aappz/wiki/TextZ#setformatmoneystring-number)
* [setFormatName(String name)](https://github.com/fentonmartin/aappz/wiki/TextZ#setformatnamestring-name)

***

You can directly use FirebaseZ and GoogleAdsZ functions with:
```
MainActivity extends AappZ {...}
```
Don't forget permissions on AndroidManifest.xml
```
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WAKE_LOCK" />
```

***

### FirebaseZ
* [firebaseLog(String type, String log)](https://github.com/fentonmartin/aappz/wiki/FirebaseZ#firebaselogstring-type-string-log)
* [firebaseLog(String event, String type, String log)](https://github.com/fentonmartin/aappz/wiki/FirebaseZ#firebaselogstring-event-string-type-string-log)
* [firebaseScreen()](https://github.com/fentonmartin/aappz/wiki/FirebaseZ#firebasescreen)
* [firebaseProperty(String property, String type)](https://github.com/fentonmartin/aappz/wiki/FirebaseZ#firebasepropertystring-property-string-type)

***

### GoogleAdsZ
* [adsGoogleBanner(String unitId, int id)](https://github.com/fentonmartin/aappz/wiki/GoogleAdsZ#adsgooglebannerstring-unitid-int-id)
* [adsGoogleBanner(String unitId, int id, AdListener listener)](https://github.com/fentonmartin/aappz/wiki/GoogleAdsZ#adsgooglebannerstring-unitid-int-id-adlistener-listener)
* [adsGoogleInterstitial(final String unitId)](https://github.com/fentonmartin/aappz/wiki/GoogleAdsZ#adsgoogleinterstitialfinal-string-unitid)
* [adsGoogleInterstitial(String unitId, AdListener listener)](https://github.com/fentonmartin/aappz/wiki/GoogleAdsZ#adsgoogleinterstitialstring-unitid-adlistener-listener)
* [adsGoogleInterstitialShow()](https://github.com/fentonmartin/aappz/wiki/GoogleAdsZ#adsgoogleinterstitialshow)
* [adsGoogleVideo(final String unitId)](https://github.com/fentonmartin/aappz/wiki/GoogleAdsZ#adsgooglevideofinal-string-unitid)
* [public void adsGoogleVideo(String unitId, RewardedVideoAdListener listener)](https://github.com/fentonmartin/aappz/wiki/GoogleAdsZ#adsgooglevideostring-unitid-rewardedvideoadlistener-listener)
* [adsGoogleVideoLoad(String unitId)](https://github.com/fentonmartin/aappz/wiki/GoogleAdsZ#adsgooglevideoloadstring-unitid)
* [adsGoogleVideoShow()](https://github.com/fentonmartin/aappz/wiki/GoogleAdsZ#adsgooglevideoshow)