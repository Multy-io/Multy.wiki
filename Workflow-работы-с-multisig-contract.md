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

Сформировать транзакцию на адрес получателя (того адреса, куда надо перевести деньги), установить свойство `multisig` => `0xADDRESS:new_request`, где 0xADDRESS - это адрес multisig wallet contract. Сумма запроса берется из суммы перевода транзакции.

### Подтверждение
Сформировать транзакцию на адрес получателя (того адреса, куда надо перевести деньги), установить свойство `multisig` => `0xADDRESS:REQ_ID:approve`, где 0xADDRESS - это адрес multisig wallet contract, REQ_ID -  ID запроса.

### Отмена подтверждения
Сформировать транзакцию на адрес получателя (того адреса, куда надо перевести деньги), установить свойство `multisig` => `0xADDRESS:REQ_ID:reject`, где 0xADDRESS - это адрес multisig wallet contract, REQ_ID -  ID запроса.


# Смартконтракты

[Контракт-фабрика](https://github.com/PashaKlybik/MultiSigWallet/blob/master/contracts/MultiSigWalletFactory.sol)

При создании контракта фабрикой в логах контракта фабрики появятся лог 
`Event:ContractInstantiation( где на первом месте будет адрес создателя нового смартконтракта(может не являться участником кошелька), на втором адрес созданного контракта multisig кошелька)`

[контракт multisig](https://github.com/PashaKlybik/MultiSigWallet/blob/master/contracts/MultiSigWallet.sol)

Перевод денег на SC 
логи:
`event Deposit(address indexed sender(адрес отправитель), uint value(Количество переведенных ETH));`


SubmitTransaction передаваемые значения: адрес получателя, количество ETH, поле data
(Должен отправлять owner контракта иначе будет отклонена транзакция)
логи:
`event Submission(uint indexed transactionId(индекс новой транзакции) );`


`event Confirmation(address indexed sender(адрес сздавшего транзакцию и подтвердившего ее), uint indexed transactionId (Номер подтверджаемой транзакции ));`

confirmTransaction передаваемые значения номер транзакции необходимой подтверждение
