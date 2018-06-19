## workflow по работе backend со мультисиг смартконтрактом.
![workflow по отправки с мультисиг кошелька ](https://raw.githubusercontent.com/Appscrunch/Multy/master/eth_multisig%20workflow_send.png)
## Создание мультисиг смартконтракта 
![workflow по созданию мультисиг кошелька ](https://raw.githubusercontent.com/Appscrunch/Multy/master/make_multisig_SC.png)


##  Multy Core API для взаимодействия с ETH Multisig contract(s)

Всё взаимодействие, как и в случае с токенами, осуществляется через специальное свойство транзакции:
`multisig`

### Создание multisig кошелька

Сформировать транзакцию на адрес multisig factory contract, установить свойство `multisig` => `new_wallet:[0xaddr1, ... 0xaddrN]:K`, где N - количество адресов, K - количество подписей для совершения транзакции.

### Запрос на оплату

Сформировать транзакцию на адрес получателя (того адреса, куда надо перевести деньги), установить свойство `multisig` => `0xADDRESS:new_request`, где 0xADDRESS - это адрес multisig wallet contract.

# Смартконтракт

[Контракт-фабрика](https://github.com/PashaKlybik/MultiSigWallet/blob/master/contracts/MultiSigWalletFactory.sol)

[контракт multisig](https://github.com/PashaKlybik/MultiSigWallet/blob/master/contracts/MultiSigWallet.sol)