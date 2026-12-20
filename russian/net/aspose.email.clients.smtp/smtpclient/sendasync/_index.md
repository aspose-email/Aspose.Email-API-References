---
title: "SmtpClient.SendAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод SmtpClient. Создаёт и отправляет указанное сообщение"
type: docs
weight: 180
url: /ru/net/aspose.email.clients.smtp/smtpclient/sendasync/
---
## SendAsync(string, string, string, string) {#sendasync_18}

Создает и отправляет указанное сообщение.

```csharp
public Task SendAsync(string from, string recipients, string subject, string body)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| from | String | Строка, содержащая адрес отправителя сообщения. |
| recipients | String | Строка, содержащая адрес получателей. |
| тема | String | Тема сообщения. |
| тело | String | Тело сообщения. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(MailMessage) {#sendasync_11}

Отправьте указанное сообщение.

```csharp
public Task SendAsync(MailMessage message)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MailMessage | Объект MailMessage, представляющий электронное письмо. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(params MailMessage[]) {#sendasync_15}

Отправьте указанное сообщение.

```csharp
public Task SendAsync(params MailMessage[] messages)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| сообщения | MailMessage[] | Массив MailMessage, представляющий электронные сообщения для отправки. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(MailMessageCollection) {#sendasync_13}

Отправьте указанную коллекцию сообщений.

```csharp
public Task SendAsync(MailMessageCollection messages)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| сообщения | MailMessageCollection | Коллекция сообщений. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(IEnumerable&lt;MailMessage&gt;) {#sendasync_16}

Отправить указанные сообщения.

```csharp
public Task SendAsync(IEnumerable<MailMessage> messages)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| сообщения | IEnumerable`1 | Объект IEnumerator, поддерживающий итерацию по сообщениям. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(IConnection, string, string, string, string) {#sendasync_7}

Создает и отправляет указанное сообщение.

```csharp
public Task SendAsync(IConnection connection, string from, string recipients, string subject, 
    string body)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| from | String | Строка, содержащая адрес отправителя сообщения. |
| recipients | String | Строка, содержащая адрес получателей. |
| тема | String | Тема сообщения. |
| тело | String | Тело сообщения. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(IConnection, MailMessage) {#sendasync}

Отправьте указанное сообщение.

```csharp
public Task SendAsync(IConnection connection, MailMessage message)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| message | MailMessage | Объект MailMessage, представляющий электронное письмо. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(IConnection, params MailMessage[]) {#sendasync_4}

Отправьте указанное сообщение.

```csharp
public Task SendAsync(IConnection connection, params MailMessage[] messages)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| сообщения | MailMessage[] | Массив MailMessage, представляющий электронные сообщения для отправки. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(IConnection, MailMessageCollection) {#sendasync_2}

Отправьте указанную коллекцию сообщений.

```csharp
public Task SendAsync(IConnection connection, MailMessageCollection messages)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| сообщения | MailMessageCollection | Коллекция сообщений. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(IConnection, IEnumerable&lt;MailMessage&gt;) {#sendasync_5}

Отправить указанные сообщения.

```csharp
public Task SendAsync(IConnection connection, IEnumerable<MailMessage> messages)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| сообщения | IEnumerable`1 | Объект IEnumerator, поддерживающий итерацию по сообщениям. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(string, string, string, string, CancellationToken) {#sendasync_19}

Создает и отправляет указанное сообщение.

```csharp
public Task SendAsync(string from, string recipients, string subject, string body, 
    CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| from | String | Строка, содержащая адрес отправителя сообщения. |
| recipients | String | Строка, содержащая адрес получателей. |
| тема | String | Тема сообщения. |
| тело | String | Тело сообщения. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(MailMessage, CancellationToken) {#sendasync_12}

Отправьте указанное сообщение.

```csharp
public Task SendAsync(MailMessage message, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MailMessage | Объект MailMessage, представляющий электронное письмо. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(CancellationToken, params MailMessage[]) {#sendasync_20}

Отправьте указанное сообщение.

```csharp
public Task SendAsync(CancellationToken token, params MailMessage[] messages)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |
| сообщения | MailMessage[] | Массив MailMessage, представляющий электронные сообщения для отправки. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(MailMessageCollection, CancellationToken) {#sendasync_14}

Отправьте указанную коллекцию сообщений.

```csharp
public Task SendAsync(MailMessageCollection messages, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| сообщения | MailMessageCollection | Коллекция сообщений. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(IEnumerable&lt;MailMessage&gt;, CancellationToken) {#sendasync_17}

Отправить указанные сообщения.

```csharp
public Task SendAsync(IEnumerable<MailMessage> messages, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| сообщения | IEnumerable`1 | Объект IEnumerator, поддерживающий итерацию по сообщениям. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(IConnection, string, string, string, string, CancellationToken) {#sendasync_8}

Создает и отправляет указанное сообщение.

```csharp
public Task SendAsync(IConnection connection, string from, string recipients, string subject, 
    string body, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| from | String | Строка, содержащая адрес отправителя сообщения. |
| recipients | String | Строка, содержащая адрес получателей. |
| тема | String | Тема сообщения. |
| тело | String | Тело сообщения. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(IConnection, MailMessage, CancellationToken) {#sendasync_1}

Отправьте указанное сообщение.

```csharp
public Task SendAsync(IConnection connection, MailMessage message, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| message | MailMessage | Объект MailMessage, представляющий электронное письмо. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(IConnection, CancellationToken, params MailMessage[]) {#sendasync_9}

Отправьте указанное сообщение.

```csharp
public Task SendAsync(IConnection connection, CancellationToken token, 
    params MailMessage[] messages)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |
| сообщения | MailMessage[] | Массив MailMessage, представляющий электронные сообщения для отправки. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(IConnection, MailMessageCollection, CancellationToken) {#sendasync_3}

Отправьте указанную коллекцию сообщений.

```csharp
public Task SendAsync(IConnection connection, MailMessageCollection messages, 
    CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| сообщения | MailMessageCollection | Коллекция сообщений. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(IConnection, IEnumerable&lt;MailMessage&gt;, CancellationToken) {#sendasync_6}

Отправить указанные сообщения.

```csharp
public Task SendAsync(IConnection connection, IEnumerable<MailMessage> messages, 
    CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| сообщения | IEnumerable`1 | Объект IEnumerator, поддерживающий итерацию по сообщениям. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(SmtpSend) {#sendasync_10}

```csharp
public Task SendAsync(SmtpSend parameters)
```

### См. также

* class [SmtpSend](../../../aspose.email.clients.smtp.models/smtpsend/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)


