---
title: "类 Appender"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Tools.Logging.Appender 类。表示 Appender 的基类。"
type: docs
weight: 19590
url: /zh/net/aspose.email.tools.logging/appender/
---
## Appender class

表示 Appender 的基类。

```csharp
public abstract class Appender : IAppender, IDisposable
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [Formatter](../../aspose.email.tools.logging/appender/formatter/) { get; set; } | 获取或设置格式化程序。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| abstract [Append](../../aspose.email.tools.logging/appender/append/)(LogEntry) | 将指定的日志条目追加到 appender。 |
| virtual [AppendHeader](../../aspose.email.tools.logging/appender/appendheader/)() | 使用特定页眉启动日志文件。 |
| virtual [Close](../../aspose.email.tools.logging/appender/close/)() | 关闭 appender。 |
| [Dispose](../../aspose.email.tools.logging/appender/dispose/)() | 释放 Appender 使用的非托管资源。 |
| virtual [Initialize](../../aspose.email.tools.logging/appender/initialize/)() | 初始化 appender 实例。 |

### 另请参见

* interface [IAppender](../iappender/)
* namespace [Aspose.Email.Tools.Logging](../../aspose.email.tools.logging/)
* assembly [Aspose.Email](../../)


