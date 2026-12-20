---
title: "ExchangeClient.AppendMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ExchangeClient. Загружает почтовое сообщение в указанный каталог"
type: docs
weight: 90
url: /ru/net/aspose.email.clients.exchange.dav/exchangeclient/appendmessage/
---
## AppendMessage(string, MailMessage) {#appendmessage}

Загружает почтовое сообщение в указанную папку

```csharp
public string AppendMessage(string folder, MailMessage message)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | Каталог, в который загружается сообщение |
| message | MailMessage | Сообщение для загрузки |

### Возвращаемое значение

URI созданного сообщения

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | Каталог не указан |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *message* равно `null` |

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessage(string, MailMessage, bool) {#appendmessage_1}

Загружает почтовое сообщение в указанную папку

```csharp
public string AppendMessage(string folder, MailMessage message, bool markAsSent)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | URI каталога, в который загружается сообщение |
| message | MailMessage | Сообщение для загрузки |
| markAsSent | Boolean | Значение, указывающее, следует ли добавить сообщение как отправленное или как черновик. |

### Возвращаемое значение

URI созданного сообщения

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | Каталог не указан |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *message* равно `null` |

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


