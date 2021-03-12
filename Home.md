Welcome to the openhab-yandex wiki!
  # Установка навыка на сервер. #

На сервере необходимы установленные пакеты nodejs, npm и mongodb
. После установки пакета mongo обязательно проверьте cocтояние сервиса mongo командой
`systemctl status mongodb. В ответе должно быть:`
  `Active: active (running) since Tue 2021-03-09 16:52:18 MSK; 3 days ago`

Для работы навыка обязательно на сервере должен быть домен и сертификаты для HTTPS подключения. Без них работать навык не будет. Сертификаты можно получить например от  LetsEncrypt или другого провайдера. Ниже приведен конфиг для сертификатов LetsEncrypt. 
Далее в папку /opt/openhab-yandex клонируем репозиторий командой: git clone https://github.com/vadim121283/openhab-yandex.git /opt/openhab-yandex.
переходим в папку и доустанавливаем зависимости

*   cd /opt/openhab-yandex/
*   npm install
*   cp config-product.js config.js
*   vim config.js

В конфигурации нужно указать пути где лежате сертификаты и указать порт. По умолчанию для HTTPS - 443, если он занят указываете свой порт (для примера 3001). Вместо mydomain.com используем имя совего домена.



    module.exports = {
      openhab: {
        host: ['https://home.myopenhab.org'],
      },
      mongodb: {
        hosts: ['127.0.0.1'],
       db: 'openhabyandex',
       user: '',
       password: '',
     },
      https: {
    privateKey: '/etc/letsencrypt/live/mydomain.com/privkey.pem',
    certificate: '/etc/letsencrypt/live/mydomain.com/cert.pem',
    ca : '/etc/letsencrypt/live/mydomain.com/chain.pem',
          port: 3001,
       },
       };

Вносим в mongo данные для авторизации в Яндекс диалогах. (Любую связку имя - пароль) их потом укажем в настройках авторизации Яндекс диалога.

     mongo
    >db.clients.insert({yClientId : "openhab_alice", clientSecret: "mysecret"} );
    >quit






  # Настройка навыка в Яндекс Диалогах #

Заходим на https://dialogs.yandex.ru/developer/skills => Создать диалог => Умный дом. 
1.     Название: Любое (это название потом будет отображаться среди навыков Алисы)
1.     Backend Endpoint URL: https://вашдомен/provider
1.     Тип доступа - выбираем приватный (доступен только Вам и не требует модерации)
1.     Имя разработчика: Ваше имя

Выбираем Связка Аккаунтов - Авторизация
Заполняем согласно скриншота указав имя своего домена и порт сервера.
![](https://github.com/vadim121283/openhab-yandex/blob/master/2021-03-12_18-23-46.png)

Сохранить - опубликовать навык.





 

