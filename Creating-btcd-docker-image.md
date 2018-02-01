1. `git clone https://github.com/KristinaEtc/btcd-image`
2. Изменить файл `btcd.conf` ([btcd.conf](https://github.com/KristinaEtc/btcd-image/blob/master/btcd.conf))
3. Собрать образ: `docker build btcd-docker .`
4. Залить образ на `dockerhub`

Прежде, чем пушить в docker-hub, авторизироваться:
```
docker login 
```

4.1. Посмотреть id образа: `docker images`

4.2. Добавить таг на свежесобранный образ: `docker tag  IMAGE_IF_FROM_4.1   multyio/btcd-testnet:1.0.0`

4.3. Запушить: `docker push multyio/btcd-testnet:1.0.0`


