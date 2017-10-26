#Secure database research for Android#

|Database name|License|Data encryption Method|Profits|Descriptions|
|-------------|-------|----------------------|-------|------------|
|Realm|[Apache 2.0](https://realm.io/legal/developer-license-terms/)|AES-256|RxJaxa, Change Listeners|[link1](https://en.wikipedia.org/wiki/Realm_(database)) [link2](https://github.com/realm/realm-java) [how to encrypt](https://www.strv.com/blog/encrypted-realm-android-keystore)|
|Firebase database|[own, not open source](https://developers.google.com/terms/)|[RNCryptor](https://github.com/TGIO/RNCryptorNative)|Cloud sync|[how-to](http://www.geero.net/2017/05/how-to-encrypt-a-google-firebase-realtime-database/) [how-to-2](https://stackoverflow.com/questions/38304258/how-to-encrypt-user-data-in-firebase)|


3. greenDAO<br /> 
  http://greenrobot.org/greendao/

* greenDao is open-source<br /> 
  https://github.com/greenrobot/greenDAO

* performance - the fastest library for android (o_O)

* license - Apache 2.0 license<br /> 
  http://greenrobot.org/eventbus/license/

* encryption (greenDAO supports SQLCipher which is a custom build of SQLite using 256-bit AES encryption)<br /> 
  http://greenrobot.org/greendao/documentation/database-encryption/

* Supports RxJava



сравнение производительности баз данных для андроид https://habrahabr.ru/post/281226/