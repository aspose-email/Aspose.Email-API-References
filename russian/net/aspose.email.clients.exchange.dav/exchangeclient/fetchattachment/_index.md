---
title: "ExchangeClient.FetchAttachment"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ExchangeClient. Получает вложение"
type: docs
weight: 160
url: /ru/net/aspose.email.clients.exchange.dav/exchangeclient/fetchattachment/
---
## ExchangeClient.FetchAttachment method

Получает вложение

```csharp
public Attachment FetchAttachment(string attachmentUri)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| attachmentUri | String | URI вложения. (URI вложения можно получить с помощью метода ListMessages(folder, ExchangeListMessagesOptions.FetchAttachmentInformation)) |

### Возвращаемое значение

[`Attachment`](../../../aspose.email/attachment/) that represents fetched attachment

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *attachmentUri* равно null или пустой |

### См. также

* class [Attachment](../../../aspose.email/attachment/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


