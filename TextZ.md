### isEmailValid(String email)
```
public static boolean isEmailValid(String email) {
        String expression = "^[\\w.\\-]+@([\\w\\-]+\\.)+[A-Z]{2,4}$";
        Pattern pattern = Pattern.compile(expression, Pattern.CASE_INSENSITIVE);
        Matcher matcher = pattern.matcher(email);
        return matcher.matches();
    }
```
### isPasswordValid(String password, int min)
```
public static boolean isPasswordValid(String password, int min) {
        return password != null && password.length() >= min;
    }
```
### isTextMatch(String text1, String text2)
```
public static boolean isTextMatch(String text1, String text2) {
        return Arrays.equals(new String[]{text1}, new String[]{text2});
    }
```
### isTextContain(String text, String contain)
```
public static boolean isTextContain(String text, String contain) {
        if (contain.equals(""))
            return true;
        if (text == null || text.equals(""))
            return false;
        Pattern pattern = Pattern.compile(contain, Pattern.CASE_INSENSITIVE + Pattern.LITERAL);
        Matcher matcher = pattern.matcher(text);
        return matcher.find();
    }
```
### getNumberClear(String number)
```
public static String getNumberClear(String number) {
        return number.replaceAll("\\D+", "");
    }
```
### getNumberFormat(String number)
```
public static String getNumberFormat(String number) {
        if (number.isEmpty())
            return "0";
        else
            return NumberFormat.getNumberInstance(Locale.GERMAN).format(Integer.parseInt(number));
    }
```
### getNumberRandom()
```
public static int getNumberRandom() {
        return (int) ((new Date().getTime() / 1000L) % Integer.MAX_VALUE);
    }
```
### setFormatMoney(String number)
```
public static String setFormatMoney(String number) {
        if (number.isEmpty())
            return "Rp 0";
        else
            return "Rp " + NumberFormat.getNumberInstance(Locale.GERMAN).format(Integer.parseInt(number));
    }
```
### setFormatName(String name)
```
public static String setFormatName(String name) {
        final int sl = name.length();
        final StringBuilder sb = new StringBuilder(sl);
        boolean lod = false;
        for (int s = 0; s < sl; s++) {
            final int cp = name.codePointAt(s);
            sb.appendCodePoint(lod ? Character.toLowerCase(cp) : Character.toUpperCase(cp));
            lod = Character.isLetterOrDigit(cp);
            if (!Character.isBmpCodePoint(cp)) s++;
        }
        return sb.toString();
    }
```