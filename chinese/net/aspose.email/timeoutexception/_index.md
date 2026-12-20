---
title: "类 TimeoutException"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.TimeoutException 类。当操作未在规定时间内完成时抛出的异常。"
type: docs
weight: 19550
url: /zh/net/aspose.email/timeoutexception/
---
## TimeoutException class

当操作未在分配的时间内完成时抛出的异常。

```csharp
public class TimeoutException : AsposeException
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [TimeoutException](timeoutexception/#constructor)() | 初始化 `TimeoutException` 类的新实例。 |
| [TimeoutException](timeoutexception/#constructor_1)(string) | 使用指定的错误信息初始化 `TimeoutException` 类的新实例。 |
| [TimeoutException](timeoutexception/#constructor_2)(string, int) | 使用由格式字符串和超时构建的错误信息初始化 `TimeoutException` 类的新实例。 |
| [TimeoutException](timeoutexception/#constructor_3)(string, params object[]) | 使用由复合格式字符串构建的错误信息初始化 `TimeoutException` 类的新实例。 |
| [TimeoutException](timeoutexception/#constructor_4)(string, string, int) | 使用由格式字符串、命令和超时构建的错误信息初始化 `TimeoutException` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [ErrorDetails](../../aspose.email/asposeexception/errordetails/) { get; } | 获取有关错误的附加信息（如果操作提供的话）。 |
| override [Message](../../aspose.email/asposeexception/message/) { get; } | 获取描述错误的消息。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [ToString](../../aspose.email/asposeexception/tostring/)() | 返回异常的类型、消息和堆栈跟踪。 |

### 另请参见

* class [AsposeException](../asposeexception/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


