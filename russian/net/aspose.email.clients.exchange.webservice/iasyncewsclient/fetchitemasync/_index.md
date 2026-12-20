---
title: "IAsyncEwsClient.FetchItemAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Получает полный элемент с вложениями"
type: docs
weight: 250
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/fetchitemasync/
---
## IAsyncEwsClient.FetchItemAsync method

Получает полный элемент с вложениями.

```csharp
public Task<MapiMessage> FetchItemAsync(string uri, 
    IEnumerable<PropertyDescriptor> extendedProperties = null, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| uri | String | URI элемента. |
| extendedProperties | IEnumerable`1 | Указанные свойства для получения. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

[`MapiMessage`](../../../aspose.email.mapi/mapimessage/) object.

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | URI элемента равен null или пустой. |

### См. также

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [PropertyDescriptor](../../../aspose.email.mapi/propertydescriptor/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


