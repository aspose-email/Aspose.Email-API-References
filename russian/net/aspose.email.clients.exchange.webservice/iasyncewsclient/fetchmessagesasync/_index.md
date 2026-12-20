---
title: "IAsyncEwsClient.FetchMessagesAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Получает указанные сообщения"
type: docs
weight: 270
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/fetchmessagesasync/
---
## IAsyncEwsClient.FetchMessagesAsync method

Извлекает указанные сообщения.

```csharp
public Task<MailMessageCollection> FetchMessagesAsync(IEnumerable<string> uris, 
    IEnumerable<PropertyDescriptor> extendedProperties = null, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| uri | IEnumerable`1 | Коллекция IEnumerable, содержащая URI сообщений для получения |
| extendedProperties | IEnumerable`1 | Перечисление расширенных свойств |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Коллекция [`MailMessageCollection`](../../../aspose.email/mailmessagecollection/) содержащая полученные сообщения

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *uris* равно `null` |

### См. также

* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* class [PropertyDescriptor](../../../aspose.email.mapi/propertydescriptor/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


