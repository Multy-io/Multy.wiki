 # RPC Multy to Golos node #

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

* newBlock // ws event when new block attached to Golos block chain
```
responce:
-blockHeight //new block number
-blockHash
-blockTime //timestamp unix time 123351211
-transactions //array of verbose transactions included in the new block
```

* new