## Как запустить консольный кошелек голоса ( подключение к офф ноде)
[Ссылка на докерах](https://hub.docker.com/r/multyio/golos/tags/)
1. Устанавливаем докер 
2. `$ docker pull multyio/golos:v0.16.4-testnet`
3. `$ docker run -i -t IMAGE_ID bash`
4. `#cli_wallet -w /golos/wallet.json -s wss://ws.golos.io`
5. Можно [отсюда](https://wiki.golos.io/3-guides/stati/sozdanie-polzovatelya-ispolzuya-cliwallet.html) смотреть пример создания и подключения акка 