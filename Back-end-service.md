# SocketIO
## Conection
Client must set next headers for creating a socketIO connection with server:
* `userID`: user identificator 
* `deviceType`: field, which identifies device type: it could be `android` or `ios`
* `jwtToken`: JWT token for user authentication

## Events
Currently there is one event, which is represented by next JSON-object in `/transactionData` event:
```
{
   transactionType: "outcoming", // or "incoming"
   amount: 122,
   status: "statusType",
   txid: "tx_id"
}
```

# Firebase 

For push notifications Multy uses Firebase Cloud Messaging. 
It is necessary to set `serverKey` and `topicName` in server config. When transaction for special user was done, back side is sending push notification to `/topicName/userID`. Currently topicName is `transactionData`.

Is user registered in several devices, all devices gets `transactionData`.

An event of transaction is similar to `socketio` event.