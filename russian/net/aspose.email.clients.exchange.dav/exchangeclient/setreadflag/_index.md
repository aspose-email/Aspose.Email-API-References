---
title: "ExchangeClient.SetReadFlag"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ExchangeClient. Помечает указанное сообщение как прочитанное"
type: docs
weight: 380
url: /ru/net/aspose.email.clients.exchange.dav/exchangeclient/setreadflag/
---
## SetReadFlag(string) {#setreadflag}

Помечает указанное сообщение как прочитанное.

```csharp
public void SetReadFlag(string messageUri)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | String | URI сообщения. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageUri* равно `null` или `empty`. |

### См. также

* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## SetReadFlag(string, bool) {#setreadflag_1}

Помечает указанное сообщение как прочитанное.

```csharp
public void SetReadFlag(string messageUri, bool suppressReceipt)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | String | URI сообщения. |
| suppressReceipt | Boolean | Значение, указывающее, следует ли подавлять отправку уведомления о прочтении. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageUri* равно `null` или `empty`. |

### См. также

* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


