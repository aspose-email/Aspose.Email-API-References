---
title: "类 Formatter"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Tools.Logging.Formatter 类。表示用于格式化日志条目消息的接口。"
type: docs
weight: 19650
url: /zh/net/aspose.email.tools.logging/formatter/
---
## Formatter class

表示用于格式化日志条目消息的接口。

```csharp
public abstract class Formatter : IFormatter
```

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [Footer](../../aspose.email.tools.logging/formatter/footer/) { get; } | 获取或设置页脚。 |
| virtual [Header](../../aspose.email.tools.logging/formatter/header/) { get; } | 获取或设置页眉。 |
| virtual [LogHeader](../../aspose.email.tools.logging/formatter/logheader/) { get; } | 获取或设置日志页眉 |
| static [DefaultFormatter](../../aspose.email.tools.logging/formatter/defaultformatter/) { get; set; } | 获取或设置默认格式化程序 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [Format](../../aspose.email.tools.logging/formatter/format/#format_1)(DateTime) | 格式化日期时间并返回要输出的字符串。 |
| virtual [Format](../../aspose.email.tools.logging/formatter/format/#format)(LogEntry) | 格式化日志条目并返回要输出的字符串。 |

### 另请参见

* interface [IFormatter](../iformatter/)
* namespace [Aspose.Email.Tools.Logging](../../aspose.email.tools.logging/)
* assembly [Aspose.Email](../../)


