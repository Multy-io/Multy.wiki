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


* newTransaction // ws event when new transaction appeared in some kind of MemPool (if such case exist)
```
-transaction // verbose transaction
```

* getBalance // call from Multy to get user's account balance
```
in params:
-account name 

responce:
-balance //balance of the user's account with all kind of tokens and tokens store statuses (in valve) 
```



* sendTransaction // call from Multy to make transaction depends on transaction Type
```
in params:
- transactionType // hardcoded value that helps us to make any kind of transfer funds/tokens manipulations
- sender // object that contain all information to make correct send
- receiver // object that contain all information about receiver
- rawTransaction //signed and serialized transaction to send
```

* trackAddresses // call from Multy to notify service to track addresses 
```
in params:
- addresses // array(slice) of addresses that service should track
out params:
- ok/error 
```

* balanceChanged // call from service to Multy to notify our user's balance was changed

