---
title: "SmtpException.SmtpException"
second_title: "Aspose.Email 的 .NET API 参考"
description: "SmtpException 构造函数。使用服务器返回的状态码初始化 SmtpException 类的新实例"
type: docs
weight: 10
url: /zh/net/aspose.email/smtpexception/smtpexception/
---
## SmtpException(SmtpStatusCode) {#constructor_1}

使用服务器返回的状态码初始化 [`SmtpException`](../) 类的新实例。

```csharp
public SmtpException(SmtpStatusCode statusCode)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| statusCode | SmtpStatusCode | SMTP 状态码。 |

### 另请参见

* enum [SmtpStatusCode](../../../aspose.email.clients.smtp/smtpstatuscode/)
* class [SmtpException](../)
* namespace [Aspose.Email](../../smtpexception/)
* assembly [Aspose.Email](../../../)

---

## SmtpException(SmtpStatusCode, string) {#constructor_2}

使用服务器返回的状态码和错误消息初始化 [`SmtpException`](../) 类的新实例。

```csharp
public SmtpException(SmtpStatusCode statusCode, string message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| statusCode | SmtpStatusCode | SMTP 状态码。 |
| message | 字符串 | 描述错误的消息。 |

### 另请参见

* enum [SmtpStatusCode](../../../aspose.email.clients.smtp/smtpstatuscode/)
* class [SmtpException](../)
* namespace [Aspose.Email](../../smtpexception/)
* assembly [Aspose.Email](../../../)

---

## SmtpException() {#constructor}

初始化 [`SmtpException`](../) 类的新实例。

```csharp
public SmtpException()
```

### 另请参见

* class [SmtpException](../)
* namespace [Aspose.Email](../../smtpexception/)
* assembly [Aspose.Email](../../../)

---

## SmtpException(string) {#constructor_3}

使用指定的错误消息初始化 [`SmtpException`](../) 类的新实例。

```csharp
public SmtpException(string message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | 字符串 | 描述错误的消息。 |

### 另请参见

* class [SmtpException](../)
* namespace [Aspose.Email](../../smtpexception/)
* assembly [Aspose.Email](../../../)

---

## SmtpException(string, SendMessagesResult) {#constructor_4}

使用错误消息和发送多条消息的结果初始化 [`SmtpException`](../) 类的新实例。

```csharp
public SmtpException(string message, SendMessagesResult result)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | 字符串 | 描述错误的消息。 |
| result | SendMessagesResult | 已发送和失败的消息。 |

### 另请参见

* class [SendMessagesResult](../../../aspose.email.clients.smtp/sendmessagesresult/)
* class [SmtpException](../)
* namespace [Aspose.Email](../../smtpexception/)
* assembly [Aspose.Email](../../../)

---

## SmtpException(string, Exception) {#constructor_6}

使用指定的错误消息和导致该异常的引用初始化 [`SmtpException`](../) 类的新实例。

```csharp
public SmtpException(string message, Exception innerException)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | 字符串 | 描述错误的消息。 |
| innerException | Exception | 导致此异常的异常，或 `null`。 |

### 另请参见

* class [SmtpException](../)
* namespace [Aspose.Email](../../smtpexception/)
* assembly [Aspose.Email](../../../)

---

## SmtpException(string, Exception, MailMessage) {#constructor_7}

为无法发送的邮件初始化一个新的 [`SmtpException`](../) 类实例。

```csharp
public SmtpException(string message, Exception innerException, MailMessage mailMessage)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | 字符串 | 描述错误的消息。 |
| innerException | Exception | 导致此异常的异常，或 `null`。 |
| mailMessage | MailMessage | 无法发送的邮件。 |

### 另请参见

* class [MailMessage](../../mailmessage/)
* class [SmtpException](../)
* namespace [Aspose.Email](../../smtpexception/)
* assembly [Aspose.Email](../../../)

---

## SmtpException(string, MailMessage) {#constructor_5}

为无法发送的邮件初始化一个新的 [`SmtpException`](../) 类实例。

```csharp
public SmtpException(string message, MailMessage mailMessage)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | 字符串 | 描述错误的消息。 |
| mailMessage | MailMessage | 无法发送的邮件。 |

### 另请参见

* class [MailMessage](../../mailmessage/)
* class [SmtpException](../)
* namespace [Aspose.Email](../../smtpexception/)
* assembly [Aspose.Email](../../../)


