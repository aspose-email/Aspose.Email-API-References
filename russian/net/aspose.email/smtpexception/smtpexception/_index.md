---
title: "SmtpException.SmtpException"
second_title: "Aspose.Email для .NET справка по API"
description: "Конструктор SmtpException. Инициализирует новый экземпляр класса SmtpException с кодом состояния, возвращённым сервером"
type: docs
weight: 10
url: /ru/net/aspose.email/smtpexception/smtpexception/
---
## SmtpException(SmtpStatusCode) {#constructor_1}

Инициализирует новый экземпляр класса [`SmtpException`](../) с кодом состояния, возвращённым сервером.

```csharp
public SmtpException(SmtpStatusCode statusCode)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| statusCode | SmtpStatusCode | Код состояния SMTP. |

### См. также

* enum [SmtpStatusCode](../../../aspose.email.clients.smtp/smtpstatuscode/)
* class [SmtpException](../)
* namespace [Aspose.Email](../../smtpexception/)
* assembly [Aspose.Email](../../../)

---

## SmtpException(SmtpStatusCode, string) {#constructor_2}

Инициализирует новый экземпляр класса [`SmtpException`](../) с кодом состояния, возвращённым сервером, и сообщением об ошибке.

```csharp
public SmtpException(SmtpStatusCode statusCode, string message)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| statusCode | SmtpStatusCode | Код состояния SMTP. |
| message | String | Сообщение, описывающее ошибку. |

### См. также

* enum [SmtpStatusCode](../../../aspose.email.clients.smtp/smtpstatuscode/)
* class [SmtpException](../)
* namespace [Aspose.Email](../../smtpexception/)
* assembly [Aspose.Email](../../../)

---

## SmtpException() {#constructor}

Инициализирует новый экземпляр класса [`SmtpException`](../).

```csharp
public SmtpException()
```

### См. также

* class [SmtpException](../)
* namespace [Aspose.Email](../../smtpexception/)
* assembly [Aspose.Email](../../../)

---

## SmtpException(string) {#constructor_3}

Инициализирует новый экземпляр класса [`SmtpException`](../) с указанным сообщением об ошибке.

```csharp
public SmtpException(string message)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | String | Сообщение, описывающее ошибку. |

### См. также

* class [SmtpException](../)
* namespace [Aspose.Email](../../smtpexception/)
* assembly [Aspose.Email](../../../)

---

## SmtpException(string, SendMessagesResult) {#constructor_4}

Инициализирует новый экземпляр класса [`SmtpException`](../) с сообщением об ошибке и результатом отправки нескольких сообщений.

```csharp
public SmtpException(string message, SendMessagesResult result)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | String | Сообщение, описывающее ошибку. |
| result | SendMessagesResult | Отправленные и неудавшиеся сообщения. |

### См. также

* class [SendMessagesResult](../../../aspose.email.clients.smtp/sendmessagesresult/)
* class [SmtpException](../)
* namespace [Aspose.Email](../../smtpexception/)
* assembly [Aspose.Email](../../../)

---

## SmtpException(string, Exception) {#constructor_6}

Инициализирует новый экземпляр класса [`SmtpException`](../) с указанным сообщением об ошибке и ссылкой на исключение, которое её вызвало.

```csharp
public SmtpException(string message, Exception innerException)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | String | Сообщение, описывающее ошибку. |
| innerException | Exception | Исключение, вызвавшее данное исключение, или `null`. |

### См. также

* class [SmtpException](../)
* namespace [Aspose.Email](../../smtpexception/)
* assembly [Aspose.Email](../../../)

---

## SmtpException(string, Exception, MailMessage) {#constructor_7}

Инициализирует новый экземпляр класса [`SmtpException`](../) для сообщения, которое не удалось отправить.

```csharp
public SmtpException(string message, Exception innerException, MailMessage mailMessage)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | String | Сообщение, описывающее ошибку. |
| innerException | Exception | Исключение, вызвавшее данное исключение, или `null`. |
| mailMessage | MailMessage | Сообщение, которое не удалось отправить. |

### См. также

* class [MailMessage](../../mailmessage/)
* class [SmtpException](../)
* namespace [Aspose.Email](../../smtpexception/)
* assembly [Aspose.Email](../../../)

---

## SmtpException(string, MailMessage) {#constructor_5}

Инициализирует новый экземпляр класса [`SmtpException`](../) для сообщения, которое не удалось отправить.

```csharp
public SmtpException(string message, MailMessage mailMessage)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | String | Сообщение, описывающее ошибку. |
| mailMessage | MailMessage | Сообщение, которое не удалось отправить. |

### См. также

* class [MailMessage](../../mailmessage/)
* class [SmtpException](../)
* namespace [Aspose.Email](../../smtpexception/)
* assembly [Aspose.Email](../../../)


