### getValue(EditText editText)
```
public String getValue(EditText editText) {
        return viewZ.getValue(editText);
    }
```
### getValueBoolean(EditText editText)
```
public boolean getValueBoolean(EditText editText) {
        return viewZ.getValueBoolean(editText);
    }
```
### getValueInt(EditText editText)
```
public int getValueInt(EditText editText) {
        return viewZ.getValueInt(editText);
    }
```
### setViewEnabled(View view, boolean isEnabled)
```
public void setViewEnabled(View view, boolean isEnabled) {
        viewZ.setViewEnabled(view, isEnabled);
    }
```
### hideKeyboard(View view)
```
public void hideKeyboard(View view) {
        InputMethodManager imm = (InputMethodManager) getSystemService(Context.INPUT_METHOD_SERVICE);
        if (imm != null) {
            imm.hideSoftInputFromWindow(view.getWindowToken(), 0);
        }
    }
```