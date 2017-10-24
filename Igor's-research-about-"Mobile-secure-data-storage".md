## f1(): ##
```
@vadimicus - best solution for **f1()** is [InstanceID](https://developers.google.com/instance-id/)
```

I get good thoughts from reading the next links

https://android-developers.googleblog.com/2011/03/identifying-app-installations.html<br /> 
```
@vadimicus "It's very bad and not secure solution. This staff is out of base secure concept"
```

https://developer.android.com/training/articles/user-data-ids.html<br />
https://stackoverflow.com/questions/8184492/best-way-to-secure-android-app-sensitive-data<br />
https://stackoverflow.com/questions/39698069/how-to-save-secret-key-securely-in-android<br />

We can observe different approaches to achieve this result. In my opinion to detect every device installation we can simply generate UUID and store it localy or save to server(?). We also need some id to detect user when he install app on different devices and already has wallet.

f2():<br />
I found and tested the next code to encrypt sha1 fingerprint.

https://stackoverflow.com/questions/15727912/sha-1-fingerprint-of-keystore-certificate<br />

```
PackageInfo info;
try {

    info = getPackageManager().getPackageInfo(
        "io.multy.android", PackageManager.GET_SIGNATURES);

    for (Signature signature : info.signatures) {
        MessageDigest md;
        md = MessageDigest.getInstance("SHA");
        md.update(signature.toByteArray());
        String something = new String(Base64.encode(md.digest(), 0));
        Log.e("Hash key", something);
    }

} catch (NameNotFoundException e1) {
    Log.e("name not found", e1.toString());
} catch (NoSuchAlgorithmException e) {
    Log.e("no such an algorithm", e.toString());
} catch (Exception e) {
    Log.e("exception", e.toString());
}
```

f3():

In my opinion we don't have to use generating mk without any password. It can be pin of physical fingerprint as use AndroidPay app, Blockchain app (Bitcoin wallet). It will be usefull to protect key from fraud, because generating without some input make difficult to verify certain user.
To detect device we need FDR-persistent ID (the ID survives factory reset). This is Settings.Secure.ANDROID_ID because
another ways have issues

IMEI: IMEI is dependent on the Simcard slot of the device, so it is not possible to get the IMEI for the devices that do not use Simcard.
```
TelephonyManager tManager = (TelephonyManager)getSystemService(Context.TELEPHONY_SERVICE);
String uuid = tManager.getDeviceId();
```
WLAN MAC Address: If device doesn’t have wifi hardware then it returns null MAC address. and user can change the device mac address.
```
WifiManager m_wm = (WifiManager)getSystemService(Context.WIFI_SERVICE); 
String m_wlanMacAdd = m_wm.getConnectionInfo().getMacAddress();
```
Bluetooth Address string:If device hasn’t bluetooth hardware then it returns null.
```
BluetoothAdapter m_BluetoothAdapter = BluetoothAdapter.getDefaultAdapter(); 
String m_bluetoothAdd = m_BluetoothAdapter.getAddress();
```

But we can use any option from list if we restrict using devices without sim-card, bluetooth, rooted devices, etc. 

https://stackoverflow.com/questions/32780052/android-unique-and-constant-device-id