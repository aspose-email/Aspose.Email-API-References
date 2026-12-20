---
title: "IAsyncEwsClient.ListMessagesAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Перечисляет сообщения в указанной папке"
type: docs
weight: 450
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listmessagesasync/
---
## ListMessagesAsync(string, string, int, MailQuery, bool, IEnumerable&lt;PropertyDescriptor&gt;, CancellationToken) {#listmessagesasync_1}

Перечислить сообщения в указанной папке.

```csharp
public Task<ExchangeMessageInfoCollection> ListMessagesAsync(string folder, string mailbox = null, 
    int maxNumberOfMessages = 0, MailQuery query = null, bool recursive = false, 
    IEnumerable<PropertyDescriptor> extendedProperties = null, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | Папка для поиска сообщений. |
| почтовый ящик | String | Почтовый ящик, используемый для инициализации класса идентификатора папки. |
| maxNumberOfMessages | Int32 | Максимальное количество сообщений. |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) который представляет критерии поиска сообщений. |
| рекурсивный | Boolean | Указывает, является ли листинг рекурсивным или нет. |
| extendedProperties | IEnumerable`1 | Расширенные свойства полученных сообщений |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder.

### См. также

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [PropertyDescriptor](../../../aspose.email.mapi/propertydescriptor/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IEnumerable&lt;string&gt;, CancellationToken) {#listmessagesasync}

Перечислить сообщения в указанной папке.

```csharp
public Task<ExchangeMessageInfoCollection> ListMessagesAsync(IEnumerable<string> ids, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| идентификаторы | IEnumerable`1 | Перечисление идентификаторов сообщений |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages with.

### См. также

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


