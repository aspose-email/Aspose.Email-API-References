---
title: "ExchangeClient.DeleteMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ExchangeClient. Удаляет почтовое сообщение"
type: docs
weight: 150
url: /ru/net/aspose.email.clients.exchange.dav/exchangeclient/deletemessage/
---
## DeleteMessage(string) {#deletemessage}

Удаляет почтовое сообщение.

```csharp
public void DeleteMessage(string messageUri)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | String | URI сообщения. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageUri* равно `empty`. |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *messageUri* равно `null`. |

### См. также

* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(string, bool) {#deletemessage_1}

Удаляет почтовое сообщение.

```csharp
public void DeleteMessage(string messageUri, bool suppressReceipt)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | String | URI сообщения. |
| suppressReceipt | Boolean | Значение, указывающее, следует ли подавлять отправку отчёта о непрочтении. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageUri* равно `empty`. |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *messageUri* равно `null`. |

### См. также

* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


