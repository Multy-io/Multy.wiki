#Api calls from Multy to Golos node#

* register // register new user
```
in params:
-account name
-account private key hash?

responce:
-success (true/false)
-error (code,value/nil)
```

* changeKey // update user's private (master) key
```
in params:
-account name
-old private key hash
-new private key hash

responce:
-success (true/false)
-error (code,value/nil)
```