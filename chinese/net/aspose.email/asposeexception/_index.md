---
title: "类 AsposeException"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.AsposeException 类。Aspose.Email 抛出的异常的基类。"
type: docs
weight: 280
url: /zh/net/aspose.email/asposeexception/
---
## AsposeException class

Aspose.Email 抛出的异常的基类。

```csharp
public class AsposeException : Exception
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [AsposeException](asposeexception/#constructor)() | 初始化 `AsposeException` 类的新实例。 |
| [AsposeException](asposeexception/#constructor_1)(Exception) | 使用导致该异常的原始异常引用初始化 `AsposeException` 类的新实例。 |
| [AsposeException](asposeexception/#constructor_2)(string) | 使用指定的错误消息初始化 `AsposeException` 类的新实例。 |
| [AsposeException](asposeexception/#constructor_3)(string, Exception) | 使用指定的错误消息和导致该异常的原始异常引用初始化 `AsposeException` 类的新实例。 |
| [AsposeException](asposeexception/#constructor_4)(string, params object[]) | 使用由复合格式字符串构建的错误消息初始化 `AsposeException` 类的新实例。 |
| [AsposeException](asposeexception/#constructor_5)(string, string) | 使用由带有一个参数的格式字符串构建的错误消息初始化 `AsposeException` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [ErrorDetails](../../aspose.email/asposeexception/errordetails/) { get; } | 获取有关错误的附加信息（如果操作提供的话）。 |
| override [Message](../../aspose.email/asposeexception/message/) { get; } | 获取描述错误的消息。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [ToString](../../aspose.email/asposeexception/tostring/)() | 返回异常的类型、消息和堆栈跟踪。 |

## 备注

捕获此类型以处理库使用其自身异常类型报告的任何错误，例如 [`FormatNotSupportedException`](../formatnotsupportedexception/)、[`SmtpException`](../smtpexception/) 或 [`ImapException`](../imapexception/)。

### 另请参见

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


