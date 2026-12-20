---
title: "类 DebugFormatter"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Tools.Logging.DebugFormatter 类。表示用于格式化日志条目消息的类。"
type: docs
weight: 19630
url: /zh/net/aspose.email.tools.logging/debugformatter/
---
## DebugFormatter class

表示用于格式化日志条目消息的类。

```csharp
public class DebugFormatter : Formatter
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [DebugFormatter](debugformatter/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [Footer](../../aspose.email.tools.logging/formatter/footer/) { get; } | 获取或设置页脚。 |
| virtual [Header](../../aspose.email.tools.logging/formatter/header/) { get; } | 获取或设置页眉。 |
| virtual [LogHeader](../../aspose.email.tools.logging/formatter/logheader/) { get; } | 获取或设置日志页眉 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [Format](../../aspose.email.tools.logging/formatter/format/)(DateTime) | 格式化日期时间并返回要输出的字符串。 |
| override [Format](../../aspose.email.tools.logging/debugformatter/format/#format)(LogEntry) | 格式化日志条目并返回要输出的字符串。 |

### 另请参见

* class [Formatter](../formatter/)
* namespace [Aspose.Email.Tools.Logging](../../aspose.email.tools.logging/)
* assembly [Aspose.Email](../../)


