---
title: "Класс EWSClient"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Clients.Exchange.WebService.EWSClient класс. Обеспечивает доступ к MS Exchange Server с использованием Exchange Web Services (EWS)"
type: docs
weight: 2280
url: /ru/net/aspose.email.clients.exchange.webservice/ewsclient/
---
## EWSClient class

Обеспечивает доступ к серверу MS Exchange с использованием Exchange Web Services (EWS).

```csharp
public abstract class EWSClient : ExchangeClientBase
```

## Свойства

| Имя | Описание |
| --- | --- |
| virtual [Credentials](../../aspose.email.clients.exchange/exchangeclientbase/credentials/) { get; set; } | Получает или задает учетные данные |
| [LogFileName](../../aspose.email.clients.exchange/exchangeclientbase/logfilename/) { get; set; } | Получает или задает имя файла журнала. |
| virtual [MailboxUri](../../aspose.email.clients.exchange/exchangeclientbase/mailboxuri/) { get; set; } | Получает или задает URI почтового ящика |
| virtual [Proxy](../../aspose.email.clients.exchange/exchangeclientbase/proxy/) { get; set; } | Получает или задает прокси. |
| virtual [Timeout](../../aspose.email.clients.exchange/exchangeclientbase/timeout/) { get; set; } | Получает или задает количество миллисекунд ожидания до истечения времени операции. Значение по умолчанию — 100 000 миллисекунд (100 секунд). |
| [UseDateInLogFileName](../../aspose.email.clients.exchange/exchangeclientbase/usedateinlogfilename/) { get; set; } | Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала. |

## Методы

| Имя | Описание |
| --- | --- |
| [Dispose](../../aspose.email.clients.exchange/exchangeclientbase/dispose/)() | Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| static [GetEWSClient](../../aspose.email.clients.exchange.webservice/ewsclient/getewsclient/#getewsclient_3)(string, ICredentials) | Инициализирует новый экземпляр класса, основанного на `EWSClient` |
| static [GetEWSClient](../../aspose.email.clients.exchange.webservice/ewsclient/getewsclient/#getewsclient_4)(string, ICredentials, WebProxy) | Инициализирует новый экземпляр класса, основанного на `EWSClient` |
| static [GetEWSClient](../../aspose.email.clients.exchange.webservice/ewsclient/getewsclient/#getewsclient_6)(string, string, string) | Инициализирует новый экземпляр класса, основанного на `EWSClient` |
| static [GetEWSClient](../../aspose.email.clients.exchange.webservice/ewsclient/getewsclient/#getewsclient_2)(ExchangeVersion, string, ICredentials, WebProxy) | Инициализирует новый экземпляр класса, основанного на `EWSClient` |
| static [GetEWSClient](../../aspose.email.clients.exchange.webservice/ewsclient/getewsclient/#getewsclient_5)(string, ICredentials, WebProxy, Dictionary&lt;string, string&gt;) | Инициализирует новый экземпляр класса, основанного на `EWSClient` |
| static [GetEWSClient](../../aspose.email.clients.exchange.webservice/ewsclient/getewsclient/#getewsclient_8)(string, string, string, string) | Инициализирует новый экземпляр класса, основанного на `EWSClient` |
| static [GetEWSClient](../../aspose.email.clients.exchange.webservice/ewsclient/getewsclient/#getewsclient_7)(string, string, string, WebProxy) | Инициализирует новый экземпляр класса, основанного на `EWSClient` |
| static [GetEWSClient](../../aspose.email.clients.exchange.webservice/ewsclient/getewsclient/#getewsclient_9)(string, string, string, string, WebProxy) | Инициализирует новый экземпляр класса, основанного на `EWSClient` |
| static [GetEWSClient](../../aspose.email.clients.exchange.webservice/ewsclient/getewsclient/#getewsclient)(ExchangeVersion, bool, string, string, ICredentials, WebProxy) | Инициализирует новый экземпляр класса, основанного на `EWSClient` |
| static [GetEWSClient](../../aspose.email.clients.exchange.webservice/ewsclient/getewsclient/#getewsclient_1)(ExchangeVersion, bool, string, string, ICredentials, WebProxy, Dictionary&lt;string, string&gt;) | Инициализирует новый экземпляр класса, основанного на `EWSClient` |
| static [GetEwsClientAsync](../../aspose.email.clients.exchange.webservice/ewsclient/getewsclientasync/)(string, ICredentials, WebProxy, CancellationToken, Dictionary&lt;string, string&gt;) | Инициализирует новый экземпляр класса, основанного на `EWSClient` |

### См. также

* class [ExchangeClientBase](../../aspose.email.clients.exchange/exchangeclientbase/)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../aspose.email.clients.exchange.webservice/)
* assembly [Aspose.Email](../../)


