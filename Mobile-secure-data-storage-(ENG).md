# Data Storage on a mobile device with limited access to a specific application. #

This article describes basic principles and the solution to the secure data storage problem in the local storage of mobile devices (android/ios) with a quick access to them from a single application without the necessity to use CAS.

## Definitions ##
* Local storage (LS) is a file located on the mobile device at which you record static application data.
* Master key (MK) is the key with the help of which we encrypt data on the LS.

## PROBLEM ##

When running a mobile app sometimes there appears certain kind  data requiring higher attention and care like private keys (in bitcoin wallet), or even a whole data base. User has to enter this key only once in on order to provide higher speed and better UI/UX of an app. Consequently developers face certain problems:

1. A violator can easily access Local Storage of the application
2. (1) means that we need to encrypt data before writing it to LS
3. (2) implies that we need to have a Master Key and to store it somewhere 
4. It is impossible to store MK in LS (chicken-and-egg problem)
5. Neither can we use CAS as it will lead to performance suffereage, what is more we even will not be able to get access to MK in case we do not have Internt connection
6. Using local mobile certification authority adds problems to the process of implementation of the app, worsens its UX, and puts all the confidential data in jeopardy  in case local CA is hacked
7. MK's hardcode within an aplication is invalid due to the possibility of reverse engineering
8. You can not make users memorize MK and enter it every time they decide to use an app on the grounds that an ordinary user can't remember a more or less secure key/password

## SOLUTION ##

Is there any sense in storing MK somewhere at all? What if a MK will generate itself in the executable code of the application at the moment we need it, be kept in the operating memory of the device for some time and then get deleted. 
In this case we can split the task into several smaller, but specific problems:

* f1() - binding MK to the installation lifecycle;
* f2() - binding MK to the release application certificate
* f3() - binding MK to a specific device

That is:
```
MK = SHA256( f1() + f2() + f3() );
```

### f1 () - Binding Master Key to the installation lifecycle ###

**Why is it necessary?**

Any operations with the installation/removal of the application must end with generation of a completely new MK. In this case we prevent violators from  being able to log MK by modifying the source code. In other words, if the application was uninstalled, new installation will lead to generation of a different MK as a result f1() execution. It means that data encrypted with MK in the previous installation will be safe.

Still we should be able to update applications.

Solution is to get an installation ID of the application that will:
* be generated from the application's code
* not change when updating application
* change when deleting and reinstalling an app
* not permit user manipulations to change/delete it

Solutions for:

* [android](https://developers.google.com/instance-id/guides/android-implementation)
* [ios](https://developers.google.com/instance-id/guides/ios-implementation#get_an_instance_id)


### f2() - Binding Master Key to the release application certificate ###

**Why is it necessary?**

We know that a violator has an access to the source code of the application, and hence they are able to make an app with the desired modifications. But if we include a signature fact of a collected build in MK generation process than restoring MK will be a real challenge withoiut an acess to this certificate.

And since the release certificates are kept and protected by the official developers, the task of hacking MK becomes much more complicated. 

That is why 
```
f2() = SHA256(signCertificate);
```

Solutions for:

* android
```
PackageInfo info;
    try {
        info = context.getPackageManager().getPackageInfo(
                context.getPackageName(), PackageManager.GET_SIGNATURES);

        for (Signature signature : info.signatures) {
            MessageDigest md = MessageDigest.getInstance(context.getString(R.string.sha));
            md.update(signature.toByteArray());
            return md.digest();
        }
    } catch (Exception e) {
        e.printStackTrace();
    }
```

* ios

Identifier for Vendor (IDFV) is used as a key.

[Link](https://developer.apple.com/documentation/uikit/uidevice/1620059-identifierforvendor) to the Apple documentation about **identifierForVendor**.

```
UIDevice.current.identifierForVendor!.uuidString
```

### f3() - binding MK to a specific device ###

**Why is it necessary?**

If we assume that violators are able to transfer an app to other device or emulator (such cases have not been recorded yet) then we should be able to verify that an application runs on the device on which it has been installed. Such popular device identifiers as EMEI, deviceID and etc are suitable to perform this function.

These identifiers can be easely faked so  the result of the execution of this function should be perceived as salt when calculating SHA256().

!!! One should understand that in case user interferes in these data device parameters  the former MK will not be generated. Therefore, decision to use this function or not largely depends on the security context of the application itself.

Solutions for: 

* android
```
Settings.Secure.getString(context.getContentResolver(), Settings.Secure.ANDROID_ID)
```
* ios


We use a token for push notifications for IOS platform.
```
func application(_ application: UIApplication, 
didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
        let token = deviceToken.map { String(format: "%02.2hhx", $0) }.joined()
        print("push token: \(token)")
        NotificationCenter.default.post(name: NSNotification.Name(rawValue: "deviceTokenNotification"),
                                        object: token)
}
```

## CONCLUSION ##
This solution is a perfect one to generate a unique MK for datat encryption. But it does not protect us from a dump of RAM at the moment of app's execution. As in this case violator will have access to the desired data no matter whether it is encryted or not.
