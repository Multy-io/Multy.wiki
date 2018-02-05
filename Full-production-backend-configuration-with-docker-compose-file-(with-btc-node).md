* Установка [docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-docker-ce-1)

* Установка [docker-compose](https://www.digitalocean.com/community/tutorials/how-to-install-docker-compose-on-ubuntu-16-04)

* Залогиниться: 
```
docker login
```

1. Создать на сервере директорию `prod` и скопировать `docker-compose-full.yml` из [Drone-CI](https://github.com/Appscrunch/Multy-CI/tree/master/backend/prod), добавить `nsqd`, `mongo`, `backend` директории. Зайти в `prod`.

**Full Folder structure should looks like this:**
```
-prod
---docker-compose-full.yml
---nsqd
---mongo
---backend
---.env
---multy.config
---btcd_configs
------btcd.conf
------rpc.key
------rpc.cert

```

2. Добавить файл переменных окружения `.env`:

```
MONGO_DATA_DIR=./mongo/data
MONGO_LOG_DIR=./mongo/logs

NSQD_DATA_DIR=./nsqd

BACKEND_LOGS=./backend/logs
BACKEND_CONF=./multy.config
BTCD_CERT=./rpc.cert

BTCD=./../../../../root/.btcd
BTCCTL=./../../../../root/.btcctl
BTCD_KEY=./../../../../root/go/bin/rpc.key
BTCD_CONF=./../../../../root/go/bin/conf

```

Выполнить команду `source .env`.

3. В эту же директорию скопировать [multy.config-example](https://github.com/Appscrunch/Multy-back/blob/master/cmd/multy.config-example) и переименовать его в `multy.config`.

Изменить в нем следующие поля:

* `mongodb:27017`
* `NSQAddress`: `nsq:4150`
* `BTCNodeAddress`: btcd-testnet:18334
* `Firebase`: ключ API для веб-приложений взять из [кабинета firebase](https://console.firebase.google.com/u/1/project/multy-wallet/settings/general/android:io.multy)
* `RestAddress`: `0.0.0.0:7778`
* `SocketioAddr`: `0.0.0.0:7780`

 
4. Запустить сервис:

```
docker-compose -f docker-compose-full.yml up
```
