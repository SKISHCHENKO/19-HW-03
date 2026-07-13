# Домашнее задание к занятию 15 «Система сбора логов Elastic Stack»


## Задание 1.

Вам необходимо поднять в докере и связать между собой:

- elasticsearch (hot и warm ноды);  
- logstash;  
- kibana;  
- filebeat.  
Logstash следует сконфигурировать для приёма по tcp json-сообщений.  

Filebeat следует сконфигурировать для отправки логов docker вашей системы в logstash.

В директории help находится манифест docker-compose и конфигурации filebeat/logstash для быстрого выполнения этого задания.

Результатом выполнения задания должны быть:

- скриншот docker ps через 5 минут после старта всех контейнеров (их должно быть 5); 
- скриншот интерфейса kibana; 
- docker-compose манифест (если вы не использовали директорию help); 
- ваши yml-конфигурации для стека (если вы не использовали директорию help).  


## Решение 1.

Для выполнения задания был использован готовый пример из директории `help`
репозитория Netology.

Был развернут стек Elastic Stack в Docker Compose, состоящий из следующих сервисов:

- Elasticsearch Hot Node (`es-hot`);  
- Elasticsearch Warm Node (`es-warm`);  
- Logstash;  
- Kibana;  
- Filebeat.  

В процессе выполнения задания были выполнены следующие настройки:

- увеличен параметр ядра Linux `vm.max_map_count=262144`, необходимый для работы Elasticsearch;  
- Logstash настроен на приём JSON-сообщений по TCP (порт `5044`);  
- Filebeat настроен на сбор Docker-логов из каталога `/var/lib/docker/containers`  
  и отправку их в Logstash (порт `5046`);  
- Kibana подключена к кластеру Elasticsearch;  
- после запуска проверена работоспособность всех сервисов и доступность веб-интерфейса Kibana. 
-  
После запуска контейнеров были проверены:

- успешный запуск всех сервисов (`docker ps`);  
- доступность Elasticsearch;  
- доступность Kibana по адресу `http://192.168.56.104:5601`;  
- успешное соединение Filebeat с Logstash;  
- создание индекса `logstash-*` в Elasticsearch.  


### Скриншот docker ps через 5 минут после старта всех контейнеров

![скриншот docker ps](img/task19_01.png)

### Скриншот интерфейса kibana

![скриншот интерфейса kibana](img/task19_02.png)

### Скриншот проверки порта и доступности kibana

![скриншот проверки порта kibana](img/task19_03.png)

---

## Задание 2. Dashboard и PromQL-запросы

Перейдите в меню создания index-patterns в kibana и создайте несколько index-patterns из имеющихся.

Перейдите в меню просмотра логов в kibana (Discover) и самостоятельно изучите, как отображаются логи и как производить поиск по логам.

В манифесте директории help также приведенно dummy-приложение, которое генерирует рандомные события в stdout-контейнера. Эти логи должны порождать индекс logstash-* в elasticsearch. Если этого индекса нет — воспользуйтесь советами и источниками из раздела «Дополнительные ссылки» этого задания.  

## Решение 2.


В Kibana был создан Data View:

- logstash-*

В разделе Discover были просмотрены документы Elasticsearch.

Был выполнен поиск по логам с использованием Kibana Query Language (KQL).

Примеры запросов:

container.name : "some_app"

message : "*ERROR*"

message : "*WARNING*"

container.name : "filebeat"

container.name : "logstash"

container.name : "kibana"

### Cкриншот создания  Data View

![Data View](img/task19_04.png)

### Скриншот меню просмотра логов в kibana (Discover)

![Data View](img/task19_05.png)