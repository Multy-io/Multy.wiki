My suggestion is to use f1() and f2() options. Getting key based on android Keystore Provider is highly secured according to the documentation. We can realize it with realm as described in their doc (see following info).

* Article about android security features.
https://developer.android.com/training/articles/keystore.html#SecurityFeatures
```
@vadimicus - I don't think that we really need Android KeyStore to keep MK there. Because of this
https://threatpost.com/android-keystore-encryption-scheme-broken-researchers-say/119092/
```

* Fortunately, identifying an installation on Android is straightforward using an Instance ID or by creating your own GUID at install time. Only the app instance for which it was provisioned can access this identifier, and it's (relatively) easily resettable because it only persists as long as the app is installed.
As a result, Instance IDs provide better privacy properties compared to non-resettable, device-scoped hardware IDs. 
https://developer.android.com/training/articles/user-data-ids.html
https://developers.google.com/instance-id/
```
@vadimicus - InstanceID is the best solution
```

* Using Android KeyStore is probably the most secure way to store the Realm’s encryption key. Here is a recommended way to use it.
Using Android’s KeyStore, generate an asymmetric RSA key, that will be stored/retrieved securely by Android. On version >= M the system requires user PIN (or finger print) to unlock the KeyStore, so even on rooted devices you have an extra layer of security.
```
@vadimicus - RSA encryption is rather strong but very slow!
In case if we want user interaction, we can include user's own pin or fingerprint for app unlock
```
Generate a symmetric key (AES), that will be used to encrypt the Realm.
Encrypt the symmetric AES key using your private RSA key.
Now it’s safe to store the encrypted AES key on filesystem (in a SharedPreferences for example).
When you need to use your encrypted Realm, retrieve your encrypted AES key, decrypt it using the public RSA key, then use it in the RealmConfiguration to open the encrypted Realm.
https://realm.io/docs/java/latest/#encryption