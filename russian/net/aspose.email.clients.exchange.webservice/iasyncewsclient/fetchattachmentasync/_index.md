---
title: "IAsyncEwsClient.FetchAttachmentAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Получает вложение"
type: docs
weight: 230
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/fetchattachmentasync/
---
## IAsyncEwsClient.FetchAttachmentAsync method

Получает вложение

```csharp
public Task<Attachment> FetchAttachmentAsync(string attachmentUri, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| attachmentUri | String | URI вложения. (URI вложения можно получить с помощью метода ListMessages(folder, ExchangeListMessagesOptions.FetchAttachmentInformation)) |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

[`Attachment`](../../../aspose.email/attachment/) that represents fetched attachment

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *attachmentUri* равно null или пустой |

### См. также

* class [Attachment](../../../aspose.email/attachment/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


