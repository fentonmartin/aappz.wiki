### setActivity(Class activity)
```
public void setActivity(Class activity) {
        startActivity(intentZ.intent(getApplicationContext(), activity));
    }
```
### setActivity(Class activity, int flag)
```
public void setActivity(Class activity, int flag) {
        startActivity(intentZ.intent(getApplicationContext(), activity, flag));
    }
```
### setActivity(Class activity, boolean bool)
```
public void setActivity(Class activity, boolean bool) {
        startActivity(intentZ.intent(getApplicationContext(), activity, IntentConstant.CONSTANT_INTENT, bool));
    }
```
### setActivity(Class activity, String text)
```
public void setActivity(Class activity, String text) {
        startActivity(intentZ.intent(getApplicationContext(), activity, IntentConstant.CONSTANT_INTENT, text));
    }
```
### setActivity(Class activity, Bundle bundle)
```
public void setActivity(Class activity, Bundle bundle) {
        startActivity(intentZ.intent(getApplicationContext(), activity, IntentConstant.CONSTANT_INTENT, bundle));
    }
```
### setActivityClear(Class activity)
```
public void setActivityClear(Class activity) {
        startActivity(intentZ.intentClear(getApplicationContext(), activity));
    }
```
### setActivityEmail(String email, String subject)
```
public void setActivityEmail(String email, String subject) {
        startActivity(intentZ.intentEmail(email, subject));
    }
```
### setActivityMarket(int id)
```
public void setActivityMarket(int id) {
        startActivity(intentZ.intentMarket(id));
    }
```
### setActivityWebsite(String website)
```
public void setActivityWebsite(String website) {
        startActivity(intentZ.intentWebsite(website));
    }
```