---
title: "Класс AutodiscoverService"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.Exchange.AutodiscoverService. Представляет привязку к службе Exchange Autodiscover"
type: docs
weight: 1690
url: /ru/net/aspose.email.clients.exchange/autodiscoverservice/
---
## AutodiscoverService class

Представляет привязку к службе Exchange Autodiscover.

```csharp
public sealed class AutodiscoverService : AutodiscoverServiceBase
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [AutodiscoverService](autodiscoverservice/#constructor)() | Инициализирует новый экземпляр класса `AutodiscoverService`. |
| [AutodiscoverService](autodiscoverservice/#constructor_1)(ExchangeVersion) | Инициализирует новый экземпляр класса `AutodiscoverService`. |
| [AutodiscoverService](autodiscoverservice/#constructor_2)(string) | Инициализирует новый экземпляр класса `AutodiscoverService`. |
| [AutodiscoverService](autodiscoverservice/#constructor_4)(Uri) | Инициализирует новый экземпляр класса `AutodiscoverService`. |
| [AutodiscoverService](autodiscoverservice/#constructor_3)(string, ExchangeVersion) | Инициализирует новый экземпляр класса `AutodiscoverService`. |
| [AutodiscoverService](autodiscoverservice/#constructor_5)(Uri, ExchangeVersion) | Инициализирует новый экземпляр класса `AutodiscoverService`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [AcceptGzipEncoding](../../aspose.email.clients.exchange/autodiscoverservicebase/acceptgzipencoding/) { get; set; } | Получает или задает значение, указывающее, следует ли принимать кодировку сжатия GZip. |
| [ClientRequestId](../../aspose.email.clients.exchange/autodiscoverservicebase/clientrequestid/) { get; set; } | Получает или задает идентификатор запроса. |
| [ConnectionGroupName](../../aspose.email.clients.exchange/autodiscoverservicebase/connectiongroupname/) { get; set; } | Получает или задает имя группы соединений для запроса. |
| [CookieContainer](../../aspose.email.clients.exchange/autodiscoverservicebase/cookiecontainer/) { get; set; } | Получает или задает контейнер cookie. |
| [Credentials](../../aspose.email.clients.exchange/autodiscoverservicebase/credentials/) { get; set; } | Получает или задает учетные данные, используемые для аутентификации с Exchange Web Services. Установка свойства Credentials автоматически устанавливает UseDefaultCredentials в false. |
| [Domain](../../aspose.email.clients.exchange/autodiscoverservice/domain/) { get; set; } | Получает или задает домен, к которому привязана эта служба. Когда это свойство задается, имя домена используется для автоматического определения URL службы Autodiscover. |
| [EnableScpLookup](../../aspose.email.clients.exchange/autodiscoverservice/enablescplookup/) { get; set; } | Получает или задает значение, указывающее, должна ли AutodiscoverService выполнять поиск записи SCP (ServiceConnectionPoint) при определении URL службы Autodiscover. |
| [HttpHeaders](../../aspose.email.clients.exchange/autodiscoverservicebase/httpheaders/) { get; } | Получает коллекцию HTTP-заголовков, которые будут отправляться с каждым запросом к EWS. |
| [HttpResponseHeaders](../../aspose.email.clients.exchange/autodiscoverservicebase/httpresponseheaders/) { get; } | Получает коллекцию HTTP-заголовков из последнего ответа. |
| [IsExternal](../../aspose.email.clients.exchange/autodiscoverservice/isexternal/) { get; } | Получает значение, указывающее, является ли служба Autodiscover, на которую указывает URL, внутренней (внутри корпоративной сети) или внешней (вне корпоративной сети). |
| [KeepAlive](../../aspose.email.clients.exchange/autodiscoverservicebase/keepalive/) { get; set; } | Получает или задает, должен ли запрос к интернет-ресурсу содержать HTTP-заголовок Connection со значением Keep-alive |
| [LogFileName](../../aspose.email.clients.exchange/autodiscoverservicebase/logfilename/) { get; set; } | Получает или задает имя файла журнала. |
| [PreAuthenticate](../../aspose.email.clients.exchange/autodiscoverservicebase/preauthenticate/) { get; set; } | Получает или задает значение, указывающее, следует ли выполнять предварительную аутентификацию HTTP. |
| [RedirectionUrlValidationCallback](../../aspose.email.clients.exchange/autodiscoverservice/redirectionurlvalidationcallback/) { get; set; } | Получает или задает обратный вызов проверки URL перенаправления. |
| [RequestedServerVersion](../../aspose.email.clients.exchange/autodiscoverservicebase/requestedserverversion/) { get; } | Получает запрошенную версию сервера. |
| [ReturnClientRequestId](../../aspose.email.clients.exchange/autodiscoverservicebase/returnclientrequestid/) { get; set; } | Получает или задает флаг, указывающий, требуется ли клиенту, чтобы сервер возвращал идентификатор запроса. |
| [SendClientLatencies](../../aspose.email.clients.exchange/autodiscoverservicebase/sendclientlatencies/) { get; set; } | Получает или задает значение, указывающее, передается ли информация о задержке клиента на сервер. |
| [ServerInfo](../../aspose.email.clients.exchange/autodiscoverservicebase/serverinfo/) { get; } | Получает информацию, связанную с сервером, обработавшим последний запрос. Будет null, если запросы не обрабатывались. |
| [Timeout](../../aspose.email.clients.exchange/autodiscoverservicebase/timeout/) { get; set; } | Получает или задает тайм-аут, используемый при отправке HTTP-запросов и получении HTTP-ответов, в миллисекундах. По умолчанию 100000. |
| [Url](../../aspose.email.clients.exchange/autodiscoverservice/url/) { get; set; } | Получает или задает URL, к которому привязана эта служба. |
| [UseDateInLogFileName](../../aspose.email.clients.exchange/autodiscoverservicebase/usedateinlogfilename/) { get; set; } | Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| [UseDefaultCredentials](../../aspose.email.clients.exchange/autodiscoverservicebase/usedefaultcredentials/) { get; set; } | Получает или задает значение, указывающее, следует ли использовать учетные данные текущего пользователя Windows для аутентификации с Exchange Web Services. Установка UseDefaultCredentials в true автоматически устанавливает свойство Credentials в null. |
| [UserAgent](../../aspose.email.clients.exchange/autodiscoverservicebase/useragent/) { get; set; } | Получает или задает пользовательский агент. |
| [WebProxy](../../aspose.email.clients.exchange/autodiscoverservicebase/webproxy/) { get; set; } | Получает или задает веб-прокси, который следует использовать при отправке запросов к EWS. Установите это свойство в null, чтобы использовать прокси по умолчанию. |

## Методы

| Имя | Описание |
| --- | --- |
| [GetUserSettings](../../aspose.email.clients.exchange/autodiscoverservice/getusersettings/)(string, params UserSettingName[]) | Получает указанные настройки для одного SMTP‑адреса. |
| [GetUsersSettings](../../aspose.email.clients.exchange/autodiscoverservice/getuserssettings/)(IEnumerable&lt;string&gt;, params UserSettingName[]) | Получает указанные настройки для набора пользователей. |

## События

| Имя | Описание |
| --- | --- |
| event [OnSerializeCustomSoapHeaders](../../aspose.email.clients.exchange/autodiscoverservicebase/onserializecustomsoapheaders/) | Предоставляет событие, которое приложения могут реализовать для отправки пользовательских SOAP-заголовков в запросах, отправляемых в Exchange. |

### См. также

* class [AutodiscoverServiceBase](../autodiscoverservicebase/)
* namespace [Aspose.Email.Clients.Exchange](../../aspose.email.clients.exchange/)
* assembly [Aspose.Email](../../)


