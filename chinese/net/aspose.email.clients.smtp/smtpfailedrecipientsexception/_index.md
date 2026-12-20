---
title: "类 SmtpFailedRecipientsException"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Smtp.SmtpFailedRecipientsException 类。SmtpFailedRecipientsException 的摘要描述"
type: docs
weight: 15980
url: /zh/net/aspose.email.clients.smtp/smtpfailedrecipientsexception/
---
## SmtpFailedRecipientsException class

SmtpFailedRecipientsException 的摘要描述。

```csharp
public class SmtpFailedRecipientsException : SmtpFailedRecipientException
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [SmtpFailedRecipientsException](smtpfailedrecipientsexception/#constructor)() | 初始化 `SmtpFailedRecipientsException` 类的新实例 |
| [SmtpFailedRecipientsException](smtpfailedrecipientsexception/#constructor_1)(string) | 初始化 `SmtpFailedRecipientsException` 类的新实例 |
| [SmtpFailedRecipientsException](smtpfailedrecipientsexception/#constructor_3)(string, Exception) | 初始化 `SmtpFailedRecipientsException` 类的新实例 |
| [SmtpFailedRecipientsException](smtpfailedrecipientsexception/#constructor_2)(string, SmtpFailedRecipientException[]) | 初始化 `SmtpFailedRecipientsException` 类的新实例 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [ErrorDetails](../../aspose.email/asposeexception/errordetails/) { get; } | 获取有关错误的附加信息（如果操作提供的话）。 |
| [FailedRecipient](../../aspose.email.clients.smtp/smtpfailedrecipientexception/failedrecipient/) { get; } | 收件人失败 |
| [InnerExceptions](../../aspose.email.clients.smtp/smtpfailedrecipientsexception/innerexceptions/) { get; } | 内部异常数组 |
| override [Message](../../aspose.email/asposeexception/message/) { get; } | 获取描述错误的消息。 |
| [OperationDetails](../../aspose.email/smtpexception/operationdetails/) { get; } | 获取操作的结果：已发送的消息和发送失败的消息，以及它们的错误。 |
| [StatusCode](../../aspose.email/smtpexception/statuscode/) { get; set; } | 获取或设置服务器返回的 SMTP 状态码。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [ToString](../../aspose.email/asposeexception/tostring/)() | 返回异常的类型、消息和堆栈跟踪。 |

### 另请参见

* class [SmtpFailedRecipientException](../smtpfailedrecipientexception/)
* namespace [Aspose.Email.Clients.Smtp](../../aspose.email.clients.smtp/)
* assembly [Aspose.Email](../../)


