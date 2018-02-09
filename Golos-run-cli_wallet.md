## Как запустить консольный кошелек голоса ( подключение к офф ноде)
[Ссылка на докерах](https://hub.docker.com/r/multyio/golos/tags/)
1. Устанавливаем докер 
2. `$ docker pull multyio/golos:v0.16.4-testnet`
3. `$ docker run -i -t IMAGE_ID bash`
4. `#cli_wallet -w /golos/wallet.json -s wss://ws.golos.io`
5. Можно [отсюда](https://wiki.golos.io/3-guides/stati/sozdanie-polzovatelya-ispolzuya-cliwallet.html) смотреть пример создания и подключения акка 

***

## Запуск тестнета 
1. Создаем docker-compose.yml файл.
2. Туда вставляем 

` version: '3.4'
services:
golos-16.4-testnet:
    image:  multyio/golos:testnet-0.16.4
    environment:
      - "STEEMD_WITNESS_NAME=cyberfounder"
      - "STEEMD_EXTRA_OPTS=--enable-stale-production"
      - "STEEMD_MINER_NAME=cyberfounder"
      - "STEEMD_PRIVATE_KEY=5JVFFWRLwz6JoP9kguuRFfytToGU6cLgBVTL9t6NB3D3BQLbUBS"
      - "STEEMD_MINING_THREADS=4"
    volumes:
      - "./testnet_chain_data:/var/lib/golosd" #For local
    ports:
      - "8092:8090"
      - "2002:2001"
`

3. Запускаем контейнер `$ docker-compose up`
4. Чтобы потушить контейнер `$ docker-compose down`

P.S. Бывает что перестают создаваться и подписываться блоки. В этом случае можно почистить папку **testnet_chain_data**
***
## Запуск ноды в mainnet 
1.  `docker run -p 8090:8090 -p 2001:2001 -it -v chain_data:/var/lib/golosd multyio/golos:mainnet-0.16.4.1`