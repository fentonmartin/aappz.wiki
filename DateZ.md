### getDatetime()
```
public static String getDatetime() {
        return new SimpleDateFormat(DateConstant.DATE_FULL).format(new Date());
    }
```
### getDatetime(String pattern)
```
public static String getDatetime(String pattern) {
        return new SimpleDateFormat(pattern).format(new Date());
    }
```
### getDatetimeSimple()
```
public static String getDatetimeSimple() {
        return new SimpleDateFormat().format(new Date());
    }
```
### getTimestamp()
```
public static long getTimestamp() {
        return new Date().getTime();
    }
```
### getTimestampString()
```
public static String getTimestampString() {
        return String.valueOf(getTimestamp());
    }
```
### getTimestampTime(long timestamp)
```
public static String getTimestampTime(long timestamp) {
        return new SimpleDateFormat(DateConstant.DATE_FULL).format(new Date(timestamp));
    }
```
### getTimestampTime(String timestamp)
```
public static String getTimestampTime(String timestamp) {
        return getTimestampTime(Long.parseLong(timestamp));
    }
```
### getTimestampTime(String pattern, long timestamp)
```
public static String getTimestampTime(String pattern, long timestamp) {
        return new SimpleDateFormat(pattern).format(new Date(timestamp));
    }
```
### getTimestampTime(String pattern, String timestamp)
```
public static String getTimestampTime(String pattern, String timestamp) {
        return getTimestampTime(pattern, Long.parseLong(timestamp));
    }
```