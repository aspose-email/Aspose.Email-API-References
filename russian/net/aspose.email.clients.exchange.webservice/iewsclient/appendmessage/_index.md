---
title: "IEWClient.AppendMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Загружает почтовое сообщение в указанную папку"
type: docs
weight: 370
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/appendmessage/
---
## AppendMessage(MapiMessage) {#appendmessage_1}

Загружает почтовое сообщение в указанную папку

```csharp
public string AppendMessage(MapiMessage mapiMessage)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mapiMessage | MapiMessage | Сообщение для загрузки |

### Возвращаемое значение

URI созданного сообщения

### См. также

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessage(MapiMessage, bool) {#appendmessage_2}

Загружает почтовое сообщение в указанную папку

```csharp
public string AppendMessage(MapiMessage mapiMessage, bool markAsSent)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mapiMessage | MapiMessage | Сообщение для загрузки |
| markAsSent | Boolean | Значение, указывающее, следует ли добавить сообщение как отправленное или как черновик. |

### Возвращаемое значение

URI созданного сообщения

### См. также

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessage(string, MapiMessage, bool) {#appendmessage_4}

Загружает почтовое сообщение в указанную папку

```csharp
public string AppendMessage(string folderUri, MapiMessage mapiMessage, bool markAsSent)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | String | URI папки, в которую загружается сообщение. |
| mapiMessage | MapiMessage | Сообщение для загрузки |
| markAsSent | Boolean | Значение, указывающее, следует ли добавить сообщение как отправленное или как черновик. |

### Возвращаемое значение

URI созданного сообщения

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | Каталог не указан |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *mapiMessage* равно `null` |

### См. также

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessage(MailMessage) {#appendmessage}

Загружает сообщение электронной почты в папку Inbox

```csharp
public string AppendMessage(MailMessage message)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MailMessage | Сообщение для загрузки |

### Возвращаемое значение

URI созданного сообщения

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessage(string, MailMessage) {#appendmessage_3}

Загружает почтовое сообщение в указанную папку

```csharp
public string AppendMessage(string folderUri, MailMessage message)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | String | URI папки, в которую загружается сообщение. |
| message | MailMessage | Сообщение для загрузки |

### Возвращаемое значение

URI созданного сообщения

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


