---
title: "IGraphClient.Send"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClient. Отправить сообщение в папке черновиков. Черновик сообщения может быть новым сообщением, черновиком ответа, черновиком ответа всем или черновиком пересылки. Затем сообщение сохраняется в папке Отправленные элементы."
type: docs
weight: 540
url: /ru/net/aspose.email.clients.graph/igraphclient/send/
---
## Send(string) {#send_3}

Отправить сообщение из папки черновиков. Черновик сообщения может быть новым черновиком, черновиком ответа, черновиком ответа всем или черновиком пересылки. Затем сообщение сохраняется в папке Отправленные.

```csharp
public void Send(string itemId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| itemId | String | Идентификатор элемента черновика сообщения |

### См. также

* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)

---

## Send(MapiMessage) {#send_1}

Отправляет электронное сообщение

```csharp
public void Send(MapiMessage message)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MapiMessage | Сообщение Mapi для отправки |

### См. также

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)

---

## Send(MapiMessage, bool) {#send_2}

Отправляет электронное сообщение

```csharp
public void Send(MapiMessage message, bool saveToSentItems)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MapiMessage | Сообщение Mapi для отправки |
| saveToSentItems | Boolean | Указывает, следует ли сохранять сообщение в папке Отправленные элементы. |

### См. также

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)

---

## Send(MailMessage) {#send}

Отправляет электронное сообщение

```csharp
public void Send(MailMessage message)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MailMessage | MailMessage[`MailMessage`](../../../aspose.email/mailmessage/) для отправки |

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)


