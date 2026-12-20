---
title: "ExchangeClient.FetchMapiMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ExchangeClient. Получает MAPI‑сообщение с указанным URI"
type: docs
weight: 170
url: /ru/net/aspose.email.clients.exchange.dav/exchangeclient/fetchmapimessage/
---
## ExchangeClient.FetchMapiMessage method

Получает MAPI‑сообщение с указанным URI.

```csharp
public MapiMessage FetchMapiMessage(string messageUri)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | String | URI сообщения. |

### Возвращаемое значение

Объект [`MapiMessage`](../../../aspose.email.mapi/mapimessage/) содержит сообщение.

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *messageUri* равно null |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageUri* является пустой строкой |

### См. также

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


