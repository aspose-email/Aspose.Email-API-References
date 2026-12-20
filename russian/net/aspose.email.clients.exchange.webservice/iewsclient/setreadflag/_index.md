---
title: "IEWSClient.SetReadFlag"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Устанавливает флаг прочтения."
type: docs
weight: 1420
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/setreadflag/
---
## SetReadFlag(string) {#setreadflag}

Устанавливает флаг прочтения.

```csharp
public void SetReadFlag(string messageUri)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | String | URI сообщения. |

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## SetReadFlag(string, bool) {#setreadflag_1}

Помечает указанное сообщение как прочитанное.

```csharp
public void SetReadFlag(string messageUri, bool isRead)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | String | URI сообщения. |
| isRead | Boolean | Значение, указывающее, было ли сообщение прочитано. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageUri* равно `null` или `empty`. |

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


