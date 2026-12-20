---
title: "类 LogEntry"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Tools.Logging.LogEntry 类。表示日志消息。包含所有日志消息所需的通用属性"
type: docs
weight: 19680
url: /zh/net/aspose.email.tools.logging/logentry/
---
## LogEntry class

表示日志消息。包含所有日志消息所需的通用属性。

```csharp
public class LogEntry
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [LogEntry](logentry/#constructor)() | 初始化 `LogEntry` 类的新实例。 |
| [LogEntry](logentry/#constructor_1)(byte[]) | 使用完整的构造函数参数创建 `LogEntry` 的新实例 |
| [LogEntry](logentry/#constructor_5)(string) | 初始化 `LogEntry` 类的新实例。 |
| [LogEntry](logentry/#constructor_3)(byte[], Encoding) | 使用完整的构造函数参数创建 `LogEntry` 的新实例 |
| [LogEntry](logentry/#constructor_2)(byte[], IDictionary&lt;string, string&gt;) | 使用完整的构造函数参数创建 `LogEntry` 的新实例 |
| [LogEntry](logentry/#constructor_9)(string, DateTime) | 初始化 `LogEntry` 类的新实例。 |
| [LogEntry](logentry/#constructor_10)(string, Exception) | 初始化 `LogEntry` 类的新实例。 |
| [LogEntry](logentry/#constructor_8)(string, IDictionary&lt;string, string&gt;) | 使用完整的构造函数参数创建 `LogEntry` 的新实例 |
| [LogEntry](logentry/#constructor_6)(string, LogLevel) | 初始化 `LogEntry` 类的新实例。 |
| [LogEntry](logentry/#constructor_4)(byte[], Encoding, IDictionary&lt;string, string&gt;) | 使用完整的构造函数参数创建 `LogEntry` 的新实例 |
| [LogEntry](logentry/#constructor_11)(string, Exception, LogLevel) | 初始化 `LogEntry` 类的新实例。 |
| [LogEntry](logentry/#constructor_7)(string, LogLevel, string, int, string, IDictionary&lt;string, string&gt;) | 使用完整的构造函数参数创建 `LogEntry` 的新实例 |
| [LogEntry](logentry/#constructor_12)(string, Exception, LogLevel, string, int, string, IDictionary&lt;string, string&gt;) | 使用完整的构造函数参数创建 `LogEntry` 的新实例 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [AppDomainName](../../aspose.email.tools.logging/logentry/appdomainname/) { get; set; } | 我们运行所在的 AppDomain |
| [BinaryDataMessage](../../aspose.email.tools.logging/logentry/binarydatamessage/) { get; set; } | 要记录的二进制消息体。 |
| [Category](../../aspose.email.tools.logging/logentry/category/) { get; set; } | 用于将日志条目路由到一个或多个接收器的类别名称。 |
| [ContextualProperties](../../aspose.email.tools.logging/logentry/contextualproperties/) { get; set; } | 要记录的键/值对字典。 |
| [ErrorMessages](../../aspose.email.tools.logging/logentry/errormessages/) { get; } | 获取带有 `LogEntry` 的错误信息 |
| [EventId](../../aspose.email.tools.logging/logentry/eventid/) { get; set; } | 事件编号或标识符。 |
| [InnerException](../../aspose.email.tools.logging/logentry/innerexception/) { get; set; } | 获取或设置内部异常对象。 |
| [MachineName](../../aspose.email.tools.logging/logentry/machinename/) { get; set; } | 计算机名称。 |
| [Message](../../aspose.email.tools.logging/logentry/message/) { get; set; } | 要记录的消息体。取自消息对象的 ToString() 方法的返回值。 |
| [MessageEncoding](../../aspose.email.tools.logging/logentry/messageencoding/) { get; set; } | 二进制消息体的编码 |
| [SequenceId](../../aspose.email.tools.logging/logentry/sequenceid/) { get; } | 日志事件的唯一标识符，自动生成且单调递增。 |
| [Severity](../../aspose.email.tools.logging/logentry/severity/) { get; set; } | 日志条目严重性，使用 [`Severity`](./severity/) 枚举表示。（未指定、信息、警告或错误） |
| [ThreadName](../../aspose.email.tools.logging/logentry/threadname/) { get; set; } | .NET 线程的名称。 |
| [TimeStamp](../../aspose.email.tools.logging/logentry/timestamp/) { get; set; } | 日志条目消息的日期和时间。 |
| [Title](../../aspose.email.tools.logging/logentry/title/) { get; set; } | 日志条目消息的附加描述。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [AddErrorMessage](../../aspose.email.tools.logging/logentry/adderrormessage/)(string) | 在消息字符串构建器的开头添加错误或警告消息。由分发器用于记录问题。 |
| [Clone](../../aspose.email.tools.logging/logentry/clone/)() | 创建一个新的 `LogEntry`，它是当前实例的副本。 |
| override [ToString](../../aspose.email.tools.logging/logentry/tostring/)() |  |

### 另请参见

* namespace [Aspose.Email.Tools.Logging](../../aspose.email.tools.logging/)
* assembly [Aspose.Email](../../)


