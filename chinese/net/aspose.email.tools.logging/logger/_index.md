---
title: "类 Logger"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Tools.Logging.Logger 类。提供日志记录功能。"
type: docs
weight: 19700
url: /zh/net/aspose.email.tools.logging/logger/
---
## Logger class

提供日志功能。

```csharp
public sealed class Logger : IDisposable
```

## 属性

| 名称 | 描述 |
| --- | --- |
| static [Debug](../../aspose.email.tools.logging/logger/debug/) { get; } | 获取调试日志记录器。 |
| [Appenders](../../aspose.email.tools.logging/logger/appenders/) { get; set; } | 获取或设置附加器列表。 |
| [Name](../../aspose.email.tools.logging/logger/name/) { get; } | 获取或设置名称。 |
| [Severity](../../aspose.email.tools.logging/logger/severity/) { get; set; } | 获取或设置严重性。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Dispose](../../aspose.email.tools.logging/logger/dispose/)() | 执行与释放、释放或重置非托管资源相关的应用程序定义任务。 |
| [IsEnabled](../../aspose.email.tools.logging/logger/isenabled/)(LogLevel) | 确定是否为指定级别启用了日志记录。 |
| [Write](../../aspose.email.tools.logging/logger/write/#write)(object) | 将指定的消息写入附加器。 |
| [Write](../../aspose.email.tools.logging/logger/write/#write_1)(string) | 将指定的消息写入附加器。 |
| [Write](../../aspose.email.tools.logging/logger/write/#write_2)(string, Exception) | 将指定的消息和异常写入附加器。 |
| [Write](../../aspose.email.tools.logging/logger/write/#write_3)(string, Exception, LogLevel) | 将指定的消息和异常写入附加器。 |
| [WriteFormat](../../aspose.email.tools.logging/logger/writeformat/)(string, params object[]) | 将消息以指定格式写入附加器。 |
| [WriteIf](../../aspose.email.tools.logging/logger/writeif/#writeif_2)(bool, object) | 如果条件为真，则将指定的消息写入附加器。 |
| [WriteIf](../../aspose.email.tools.logging/logger/writeif/#writeif_4)(bool, string) | 如果条件为真，则将指定的消息写入附加器。 |
| [WriteIf](../../aspose.email.tools.logging/logger/writeif/#writeif)(LogLevel, string) | 如果已启用日志级别，则写入指定的消息。 |
| [WriteIf](../../aspose.email.tools.logging/logger/writeif/#writeif_3)(bool, object, Exception) | 如果条件为真，则将指定的消息和异常写入附加器。 |
| [WriteIf](../../aspose.email.tools.logging/logger/writeif/#writeif_1)(LogLevel, string, Exception) | 如果已启用日志级别，则写入指定的消息和异常。 |
| [WriteLine](../../aspose.email.tools.logging/logger/writeline/#writeline)() | 将空行写入附加器。 |
| [WriteLine](../../aspose.email.tools.logging/logger/writeline/#writeline_1)(object) | 将指定的消息写入附加器。 |
| [WriteLine](../../aspose.email.tools.logging/logger/writeline/#writeline_2)(string) | 将指定的消息写入附加器。 |

### 另请参见

* namespace [Aspose.Email.Tools.Logging](../../aspose.email.tools.logging/)
* assembly [Aspose.Email](../../)


