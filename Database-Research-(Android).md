# Secure database research for Android #

|Database name|License|Data encryption Method|Profits|Descriptions|
|-------------|-------|----------------------|-------|------------|
|Realm|[Apache 2.0](https://realm.io/legal/developer-license-terms/)|AES-256|RxJaxa, Change Listeners|[link1](https://en.wikipedia.org/wiki/Realm_(database)), [link2](https://github.com/realm/realm-java), [how to encrypt](https://www.strv.com/blog/encrypted-realm-android-keystore)|
|Firebase database|[own, not open source](https://developers.google.com/terms/)|[RNCryptor](https://github.com/TGIO/RNCryptorNative)|Cloud sync|[how-to](http://www.geero.net/2017/05/how-to-encrypt-a-google-firebase-realtime-database/), [how-to-2](https://stackoverflow.com/questions/38304258/how-to-encrypt-user-data-in-firebase)|
|greenDAO|[Apache 2.0](http://greenrobot.org/eventbus/license/)|[AES-256](  http://greenrobot.org/greendao/documentation/database-encryption/)|RxJava|[what-is](http://greenrobot.org/greendao/), The fastest DB for Android|
|SQLChipher|[own, must read](https://www.zetetic.net/contributions/)|???|????|[Base link](https://github.com/sqlcipher/android-database-sqlcipher)|


|Database name|20000 items inserting|100000 items inserting|getting from 36800|getting from 100000|
|-------------|---------------------|----------------------|------------------|-------------------|
|Realm|2 min 43 sec 331 ms|17 min 50 sec 987 ms|13 ms(34800)|38 ms(34800 item)|
|Realm|2 min 52 sec 689 ms|17 min 17 sec 968 ms|--|10 ms(78800 item)|
|Realm|--|--|--|10 ms(93828 item)|
|GreedDao|2 min 41 sec 258 ms|13 min 25 sec 822 ms|19 ms(34800 item)|8 ms(34800 item)|
|GreedDao|--|13 min 21 sec 481 ms|--|29 ms(78800)|
|GreedDao|--|--|--|52 ms(93828)|
|SQLiteCipher|--|13 min 23 sec 822 ms|--|48 ms(45634 item)|
|SQLiteCipher|--|13 min 16 sec 104 ms|--|46 ms(23588 item)|
|SQLiteCipher|--|14 min 09 sec 068 ms|--|44 ms(98345 item)|






сравнение производительности баз данных для андроид https://habrahabr.ru/post/281226/