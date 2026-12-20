---
title: "Класс AutodiscoverServiceBase"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.Exchange.AutodiscoverServiceBase. Представляет абстрактную привязку к службе Autodiscover."
type: docs
weight: 1700
url: /ru/net/aspose.email.clients.exchange/autodiscoverservicebase/
---
## AutodiscoverServiceBase class

Представляет абстрактную привязку к службе Autodiscover.

```csharp
public abstract class AutodiscoverServiceBase
```

## Свойства

| Имя | Описание |
| --- | --- |
| [AcceptGzipEncoding](../../aspose.email.clients.exchange/autodiscoverservicebase/acceptgzipencoding/) { get; set; } | Получает или задает значение, указывающее, следует ли принимать кодировку сжатия GZip. |
| [ClientRequestId](../../aspose.email.clients.exchange/autodiscoverservicebase/clientrequestid/) { get; set; } | Получает или задает идентификатор запроса. |
| [ConnectionGroupName](../../aspose.email.clients.exchange/autodiscoverservicebase/connectiongroupname/) { get; set; } | Получает или задает имя группы соединений для запроса. |
| [CookieContainer](../../aspose.email.clients.exchange/autodiscoverservicebase/cookiecontainer/) { get; set; } | Получает или задает контейнер cookie. |
| [Credentials](../../aspose.email.clients.exchange/autodiscoverservicebase/credentials/) { get; set; } | Получает или задает учетные данные, используемые для аутентификации с Exchange Web Services. Установка свойства Credentials автоматически устанавливает UseDefaultCredentials в false. |
| [HttpHeaders](../../aspose.email.clients.exchange/autodiscoverservicebase/httpheaders/) { get; } | Получает коллекцию HTTP-заголовков, которые будут отправляться с каждым запросом к EWS. |
| [HttpResponseHeaders](../../aspose.email.clients.exchange/autodiscoverservicebase/httpresponseheaders/) { get; } | Получает коллекцию HTTP-заголовков из последнего ответа. |
| [KeepAlive](../../aspose.email.clients.exchange/autodiscoverservicebase/keepalive/) { get; set; } | Получает или задает, должен ли запрос к интернет-ресурсу содержать HTTP-заголовок Connection со значением Keep-alive |
| [LogFileName](../../aspose.email.clients.exchange/autodiscoverservicebase/logfilename/) { get; set; } | Получает или задает имя файла журнала. |
| [PreAuthenticate](../../aspose.email.clients.exchange/autodiscoverservicebase/preauthenticate/) { get; set; } | Получает или задает значение, указывающее, следует ли выполнять предварительную аутентификацию HTTP. |
| [RequestedServerVersion](../../aspose.email.clients.exchange/autodiscoverservicebase/requestedserverversion/) { get; } | Получает запрошенную версию сервера. |
| [ReturnClientRequestId](../../aspose.email.clients.exchange/autodiscoverservicebase/returnclientrequestid/) { get; set; } | Получает или задает флаг, указывающий, требуется ли клиенту, чтобы сервер возвращал идентификатор запроса. |
| [SendClientLatencies](../../aspose.email.clients.exchange/autodiscoverservicebase/sendclientlatencies/) { get; set; } | Получает или задает значение, указывающее, передается ли информация о задержке клиента на сервер. |
| [ServerInfo](../../aspose.email.clients.exchange/autodiscoverservicebase/serverinfo/) { get; } | Получает информацию, связанную с сервером, обработавшим последний запрос. Будет null, если запросы не обрабатывались. |
| [Timeout](../../aspose.email.clients.exchange/autodiscoverservicebase/timeout/) { get; set; } | Получает или задает тайм-аут, используемый при отправке HTTP-запросов и получении HTTP-ответов, в миллисекундах. По умолчанию 100000. |
| [UseDateInLogFileName](../../aspose.email.clients.exchange/autodiscoverservicebase/usedateinlogfilename/) { get; set; } | Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| [UseDefaultCredentials](../../aspose.email.clients.exchange/autodiscoverservicebase/usedefaultcredentials/) { get; set; } | Получает или задает значение, указывающее, следует ли использовать учетные данные текущего пользователя Windows для аутентификации с Exchange Web Services. Установка UseDefaultCredentials в true автоматически устанавливает свойство Credentials в null. |
| [UserAgent](../../aspose.email.clients.exchange/autodiscoverservicebase/useragent/) { get; set; } | Получает или задает пользовательский агент. |
| [WebProxy](../../aspose.email.clients.exchange/autodiscoverservicebase/webproxy/) { get; set; } | Получает или задает веб-прокси, который следует использовать при отправке запросов к EWS. Установите это свойство в null, чтобы использовать прокси по умолчанию. |

## События

| Имя | Описание |
| --- | --- |
| event [OnSerializeCustomSoapHeaders](../../aspose.email.clients.exchange/autodiscoverservicebase/onserializecustomsoapheaders/) | Предоставляет событие, которое приложения могут реализовать для отправки пользовательских SOAP-заголовков в запросах, отправляемых в Exchange. |

### См. также

* namespace [Aspose.Email.Clients.Exchange](../../aspose.email.clients.exchange/)
* assembly [Aspose.Email](../../)


