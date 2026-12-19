---
title: "Класс Aspose::Email::Clients::Exchange::AutodiscoverServiceBase"
linktitle: "AutodiscoverServiceBase"
articleTitle: "AutodiscoverServiceBase"
second_title: "Aspose.Email for C++"
description: "Представляет абстрактную привязку к службе Autodiscover."
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.exchange/autodiscoverservicebase/
---

## AutodiscoverServiceBase class

Представляет абстрактную привязку к службе Autodiscover.

## Конструкторы

| Имя | Описание |
| --- | --- |
| [AutodiscoverServiceBase (2 overloads)](./autodiscoverservicebase/) | Инициализирует новый экземпляр класса AutodiscoverServiceBase. |

## Методы

| Имя | Описание |
| --- | --- |
| [CustomXmlSerializationDelegate](./customxmlserializationdelegate/) | Определяет делегат, который используется для разрешения приложениям генерировать пользовательский XML при отправке SOAP‑запросов в Exchange. |
| [DoOnSerializeCustomSoapHeaders](./doonserializecustomsoapheaders/) | Вызывает пользовательские обработчики событий сериализации заголовка SOAP, если они определены. |
| [get_AcceptGzipEncoding](./get_acceptgzipencoding/) | Возвращает значение, указывающее, следует ли принимать кодировку сжатия GZip. |
| [get_ClientRequestId](./get_clientrequestid/) | Возвращает идентификатор запроса. |
| [get_ConnectionGroupName](./get_connectiongroupname/) | Возвращает имя группы соединений для запроса. |
| [get_CookieContainer](./get_cookiecontainer/) | Получает контейнер cookie. |
| [get_Credentials](./get_credentials/) | Возвращает учетные данные, используемые для аутентификации в Exchange Web Services. Установка свойства Credentials автоматически устанавливает UseDefaultCredentials в false. |
| [get_HttpHeaders](./get_httpheaders/) | Возвращает коллекцию HTTP‑заголовков, которые будут отправлены с каждым запросом к EWS. |
| [get_HttpResponseHeaders](./get_httpresponseheaders/) | Возвращает коллекцию HTTP‑заголовков из последнего ответа. |
| [get_KeepAlive](./get_keepalive/) | Возвращает, должен ли запрос к интернет‑ресурсу содержать HTTP‑заголовок Connection со значением Keep-alive. |
| [get_LogFileName](./get_logfilename/) | Получает имя файла журнала |
| [get_Logger](./get_logger/) | Диагностический регистратор |
| [get_PreAuthenticate](./get_preauthenticate/) | Возвращает значение, указывающее, следует ли выполнять предварительную аутентификацию HTTP. |
| [get_RequestedServerVersion](./get_requestedserverversion/) | Возвращает запрошенную версию сервера. |
| [get_ReturnClientRequestId](./get_returnclientrequestid/) | Получает флаг, указывающий, требуется ли клиенту, чтобы сервер возвращал идентификатор запроса. |
| [get_SendClientLatencies](./get_sendclientlatencies/) | Возвращает значение, указывающее, отправляется ли информация о задержке клиента на сервер. |
| [get_ServerInfo](./get_serverinfo/) | Возвращает информацию, связанную с сервером, обработавшим последний запрос. Будет null, если запросы не обрабатывались. |
| [get_SessionKey](./get_sessionkey/) | Возвращает ключ сеанса. |
| [get_SuppressXmlVersionHeader](./get_suppressxmlversionheader/) | Для тестирования: подавляет генерацию заголовка версии SOAP. |
| [get_Timeout](./get_timeout/) | Возвращает тайм‑аут, используемый при отправке HTTP‑запросов и получении HTTP‑ответов, в миллисекундах. По умолчанию 100000. |
| [get_TimeZone](./get_timezone/) | Возвращает часовой пояс, к которому привязан этот сервис. |
| [get_UseDateInLogFileName](./get_usedateinlogfilename/) | Получает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| [get_UseDefaultCredentials](./get_usedefaultcredentials/) | Возвращает значение, указывающее, следует ли использовать учетные данные текущего пользователя Windows для аутентификации в Exchange Web Services. Установка UseDefaultCredentials в true автоматически устанавливает свойство Credentials в null. |
| [get_UserAgent](./get_useragent/) | Получает пользовательский агент. |
| [get_WebProxy](./get_webproxy/) | Получает веб‑прокси, который должен использоваться при отправке запросов к EWS. Установите это свойство в null, чтобы использовать прокси по умолчанию. |
| [initializeLogger](./initializelogger/) |  |
| [InternalProcessHttpErrorResponse](./internalprocesshttperrorresponse/) | Обрабатывает ответ HTTP с ошибкой |
| [Log (5 overloads)](./log/) |  |
| [PrepareHttpWebRequestForUrl](./preparehttpwebrequestforurl/) | Создаёт экземпляр HttpWebRequest и инициализирует его соответствующими параметрами на основе конфигурации этого сервисного объекта. |
| [SaveHttpResponseHeaders](./savehttpresponseheaders/) | Сохраняет заголовки HTTP‑ответа. |
| [set_AcceptGzipEncoding](./set_acceptgzipencoding/) | Устанавливает значение, указывающее, следует ли принимать кодировку сжатия GZip. |
| [set_ClientRequestId](./set_clientrequestid/) | Устанавливает идентификатор запроса. |
| [set_ConnectionGroupName](./set_connectiongroupname/) | Устанавливает имя группы соединений для запроса. |
| [set_CookieContainer](./set_cookiecontainer/) | Устанавливает контейнер cookie. |
| [set_Credentials](./set_credentials/) | Устанавливает учётные данные, используемые для аутентификации в Exchange Web Services. Установка свойства Credentials автоматически устанавливает UseDefaultCredentials в false. |
| [set_KeepAlive](./set_keepalive/) | Устанавливает, должно ли запрос к интернет‑ресурсу содержать заголовок HTTP Connection со значением Keep-alive |
| [set_LogFileName](./set_logfilename/) | Устанавливает имя файла журнала |
| [set_PreAuthenticate](./set_preauthenticate/) | Устанавливает значение, указывающее, следует ли выполнять предварительную аутентификацию HTTP. |
| [set_ReturnClientRequestId](./set_returnclientrequestid/) | Устанавливает флаг, указывающий, требуется ли клиенту, чтобы сервер возвращал идентификатор запроса. |
| [set_SendClientLatencies](./set_sendclientlatencies/) | Устанавливает значение, указывающее, отправляется ли информация о задержке клиента на сервер. |
| [set_ServerInfo](./set_serverinfo/) | Возвращает информацию, связанную с сервером, обработавшим последний запрос. Будет null, если запросы не обрабатывались. |
| [set_SuppressXmlVersionHeader](./set_suppressxmlversionheader/) | Для тестирования: подавляет генерацию заголовка версии SOAP. |
| [set_Timeout](./set_timeout/) | Устанавливает тайм‑аут, используемый при отправке HTTP‑запросов и получении HTTP‑ответов, в миллисекундах. По умолчанию 100000. |
| [set_UseDateInLogFileName](./set_usedateinlogfilename/) | Устанавливает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| [set_UseDefaultCredentials](./set_usedefaultcredentials/) | Устанавливает значение, указывающее, следует ли использовать учётные данные текущего пользователя Windows для аутентификации в Exchange Web Services. Установка UseDefaultCredentials в true автоматически устанавливает свойство Credentials в null. |
| [set_UserAgent](./set_useragent/) | Устанавливает пользовательский агент. |
| [set_WebProxy](./set_webproxy/) | Устанавливает веб‑прокси, который должен использоваться при отправке запросов к EWS. Установите это свойство в null, чтобы использовать прокси по умолчанию. |
| [AutodiscoverRequest](./autodiscoverrequest/) |  |
| [AutodiscoverService](./autodiscoverservice/) |  |
| [AccountIsLocked](./accountislocked/) | Специальный код состояния HTTP, указывающий, что учётная запись заблокирована. |
| [OnSerializeCustomSoapHeaders](./onserializecustomsoapheaders/) | Предоставляет событие, которое приложения могут реализовать для отправки пользовательских заголовков SOAP в запросах, отправляемых в Exchange. |

