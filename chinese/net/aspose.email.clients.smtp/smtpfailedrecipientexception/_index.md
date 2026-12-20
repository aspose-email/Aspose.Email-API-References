---
title: "类 SmtpFailedRecipientException"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Smtp.SmtpFailedRecipientException 类。表示当指定的收件人错误时产生的异常"
type: docs
weight: 15970
url: /zh/net/aspose.email.clients.smtp/smtpfailedrecipientexception/
---
## SmtpFailedRecipientException class

表示当指定收件人错误时产生的异常。

```csharp
public class SmtpFailedRecipientException : SmtpException
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [SmtpFailedRecipientException](smtpfailedrecipientexception/#constructor)() | 初始化 `SmtpFailedRecipientException` 类的新实例 |
| [SmtpFailedRecipientException](smtpfailedrecipientexception/#constructor_3)(string) | 初始化 `SmtpFailedRecipientException` 类的新实例 |
| [SmtpFailedRecipientException](smtpfailedrecipientexception/#constructor_1)(SmtpStatusCode, string) | 初始化 `SmtpFailedRecipientException` 类的新实例 |
| [SmtpFailedRecipientException](smtpfailedrecipientexception/#constructor_4)(string, Exception) | 初始化 `SmtpFailedRecipientException` 类的新实例 |
| [SmtpFailedRecipientException](smtpfailedrecipientexception/#constructor_2)(SmtpStatusCode, string, string) | 初始化 `SmtpFailedRecipientException` 类的新实例 |
| [SmtpFailedRecipientException](smtpfailedrecipientexception/#constructor_5)(string, string, Exception) | 初始化 `SmtpFailedRecipientException` 类的新实例 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [ErrorDetails](../../aspose.email/asposeexception/errordetails/) { get; } | 获取有关错误的附加信息（如果操作提供的话）。 |
| [FailedRecipient](../../aspose.email.clients.smtp/smtpfailedrecipientexception/failedrecipient/) { get; } | 收件人失败 |
| override [Message](../../aspose.email/asposeexception/message/) { get; } | 获取描述错误的消息。 |
| [OperationDetails](../../aspose.email/smtpexception/operationdetails/) { get; } | 获取操作的结果：已发送的消息和发送失败的消息，以及它们的错误。 |
| [StatusCode](../../aspose.email/smtpexception/statuscode/) { get; set; } | 获取或设置服务器返回的 SMTP 状态码。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [ToString](../../aspose.email/asposeexception/tostring/)() | 返回异常的类型、消息和堆栈跟踪。 |

### 另请参见

* class [SmtpException](../../aspose.email/smtpexception/)
* namespace [Aspose.Email.Clients.Smtp](../../aspose.email.clients.smtp/)
* assembly [Aspose.Email](../../)


