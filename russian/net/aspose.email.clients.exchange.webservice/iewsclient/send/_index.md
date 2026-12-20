---
title: "IEWSClient.Send"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Отправляет указанное сообщение"
type: docs
weight: 1400
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/send/
---
## Send(MailMessage) {#send}

Отправляет указанное сообщение.

```csharp
public void Send(MailMessage message)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MailMessage | Сообщение. |

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## Send(string, string, string, string) {#send_2}

Отправляет указанное сообщение

```csharp
public void Send(string from, string to, string subject, string body)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| from | String | Адрес отправителя |
| to | String | Адрес получателя |
| тема | String | Тема сообщения |
| тело | String | Тело сообщения |

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## Send(MailMessage, FollowUpOptions) {#send_1}

Отправляет сообщение.

```csharp
public void Send(MailMessage message, FollowUpOptions messageOptions)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MailMessage | Объект [`MailMessage`](../../../aspose.email/mailmessage/) для отправки. |
| messageOptions | FollowUpOptions | Объект [`FollowUpOptions`](../../../aspose.email.mapi/followupoptions/), который представляет дополнительные параметры для использования флагов последующего действия и кнопок голосования. |

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [FollowUpOptions](../../../aspose.email.mapi/followupoptions/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


