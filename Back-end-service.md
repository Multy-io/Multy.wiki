# SocketIO
## Conection
Client must set next headers for creating a socketIO connection with server:
* `userID`: user identificator 
* `deviceType`: field, which identifies device type: it could be `android` or `mac`
* `jwtToken`: JWT token for user authentication

## Events
Currently there is one event, which is represented by next JSON-object in `transaction` event:
```
{
   user_id: "userID",
   type: "outcoming", // or "incoming"
   amount: 122,
   txid: "tx_id"
}
```