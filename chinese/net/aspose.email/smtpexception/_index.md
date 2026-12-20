---
title: "类 SmtpException"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.SmtpException 类。当 SMTP 客户端无法完成操作时抛出的异常"
type: docs
weight: 18970
url: /zh/net/aspose.email/smtpexception/
---
## SmtpException class

当 SMTP 客户端无法完成操作时抛出的异常。

```csharp
public class SmtpException : AsposeException
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [SmtpException](smtpexception/#constructor)() | 初始化 `SmtpException` 类的新实例。 |
| [SmtpException](smtpexception/#constructor_1)(SmtpStatusCode) | 使用服务器返回的状态码初始化 `SmtpException` 类的新实例。 |
| [SmtpException](smtpexception/#constructor_3)(string) | 使用指定的错误消息初始化 `SmtpException` 类的新实例。 |
| [SmtpException](smtpexception/#constructor_2)(SmtpStatusCode, string) | 使用服务器返回的状态码和错误消息初始化 `SmtpException` 类的新实例。 |
| [SmtpException](smtpexception/#constructor_6)(string, Exception) | 使用指定的错误消息和导致该异常的引用初始化 `SmtpException` 类的新实例。 |
| [SmtpException](smtpexception/#constructor_5)(string, MailMessage) | 为无法发送的消息初始化 `SmtpException` 类的新实例。 |
| [SmtpException](smtpexception/#constructor_4)(string, SendMessagesResult) | 使用错误消息和发送多条消息的结果初始化 `SmtpException` 类的新实例。 |
| [SmtpException](smtpexception/#constructor_7)(string, Exception, MailMessage) | 为无法发送的消息初始化 `SmtpException` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [ErrorDetails](../../aspose.email/asposeexception/errordetails/) { get; } | 获取有关错误的附加信息（如果操作提供的话）。 |
| override [Message](../../aspose.email/asposeexception/message/) { get; } | 获取描述错误的消息。 |
| [OperationDetails](../../aspose.email/smtpexception/operationdetails/) { get; } | 获取操作的结果：已发送的消息和发送失败的消息，以及它们的错误。 |
| [StatusCode](../../aspose.email/smtpexception/statuscode/) { get; set; } | 获取或设置服务器返回的 SMTP 状态码。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [ToString](../../aspose.email/asposeexception/tostring/)() | 返回异常的类型、消息和堆栈跟踪。 |

## 备注

当一次发送多条消息时，[`OperationDetails`](./operationdetails/) 会指示哪些消息已发送，哪些失败。

### 另请参见

* class [AsposeException](../asposeexception/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


