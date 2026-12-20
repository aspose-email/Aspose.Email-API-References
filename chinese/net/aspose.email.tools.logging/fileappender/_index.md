---
title: "类 FileAppender"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Tools.Logging.FileAppender 类。表示文件附加器"
type: docs
weight: 19640
url: /zh/net/aspose.email.tools.logging/fileappender/
---
## FileAppender class

表示文件 appender。

```csharp
public sealed class FileAppender : Appender
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [FileAppender](fileappender/#constructor)() | 初始化 FileAppender 类的新实例。 |
| [FileAppender](fileappender/#constructor_1)(string) | 初始化 FileAppender 类的新实例。 |
| [FileAppender](fileappender/#constructor_3)(string, bool) | 初始化 FileAppender 类的新实例。 |
| [FileAppender](fileappender/#constructor_2)(string, IFormatter) | 初始化 FileAppender 类的新实例。 |
| [FileAppender](fileappender/#constructor_4)(string, bool, IFormatter) | 初始化 FileAppender 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Encoding](../../aspose.email.tools.logging/fileappender/encoding/) { get; set; } | 获取或设置编码。 |
| [FileName](../../aspose.email.tools.logging/fileappender/filename/) { get; set; } | 获取或设置文件名。 |
| [Formatter](../../aspose.email.tools.logging/appender/formatter/) { get; set; } | 获取或设置格式化程序。 |
| [UseDate](../../aspose.email.tools.logging/fileappender/usedate/) { get; set; } | 获取或设置指示是否在日志中使用日期的值。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [Append](../../aspose.email.tools.logging/fileappender/append/#append)(LogEntry) | 将日志条目信息追加到附加器。 |
| [Append](../../aspose.email.tools.logging/fileappender/append/#append_1)(LogEntry[]) | 将一组日志条目追加到附加器。 |
| override [AppendHeader](../../aspose.email.tools.logging/fileappender/appendheader/)() | 使用特定页眉启动日志文件。 |
| override [Close](../../aspose.email.tools.logging/fileappender/close/)() | 关闭 appender。 |
| [Dispose](../../aspose.email.tools.logging/appender/dispose/)() | 释放 Appender 使用的非托管资源。 |
| virtual [Initialize](../../aspose.email.tools.logging/appender/initialize/)() | 初始化 appender 实例。 |

### 另请参见

* class [Appender](../appender/)
* namespace [Aspose.Email.Tools.Logging](../../aspose.email.tools.logging/)
* assembly [Aspose.Email](../../)


