[Link to the task](https://github.com/Appscrunch/Multy/wiki/Mobile-secure-data-storage)

### f1() ###

Main protection for our key is [InstanceID](https://developers.google.com/instance-id/guides/android-implementation)

CODE:
```
InstanceID.getInstance(context).getId();
```

### f2() ###

**Local password/Fingerprint protection**

For the protection improvement one can add application's password/fingerprint protection.

For now we return empty string.

### f3() ###

[Here](https://developer.android.com/reference/android/provider/Settings.Secure.html#ANDROID_ID) is Documentation about Android_ID.

CODE:
```
Settings.Secure.getString(contentResolver, Settings.Secure.ANDROID_ID);
```