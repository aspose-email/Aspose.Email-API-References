---
title: "类 StandardFormatter"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Tools.Logging.StandardFormatter 类。表示用于格式化日志条目消息的类"
type: docs
weight: 19750
url: /zh/net/aspose.email.tools.logging/standardformatter/
---
## StandardFormatter class

表示用于格式化日志条目消息的类。

```csharp
public class StandardFormatter : Formatter
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [StandardFormatter](standardformatter/#constructor)() | 初始化 `StandardFormatter` 类的新实例。 |
| [StandardFormatter](standardformatter/#constructor_1)(string) | 初始化 `StandardFormatter` 类的新实例。 |
| [StandardFormatter](standardformatter/#constructor_2)(StringBuilder) | 初始化 `StandardFormatter` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| override [Footer](../../aspose.email.tools.logging/standardformatter/footer/) { get; } | 获取页脚字符串。 |
| override [Header](../../aspose.email.tools.logging/standardformatter/header/) { get; } | 获取日志头部。 |
| virtual [LogHeader](../../aspose.email.tools.logging/formatter/logheader/) { get; } | 获取或设置日志页眉 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [Format](../../aspose.email.tools.logging/formatter/format/)(DateTime) | 格式化日期时间并返回要输出的字符串。 |
| override [Format](../../aspose.email.tools.logging/standardformatter/format/#format)(LogEntry) | 格式化日志条目并返回要输出的字符串。 |

### 另请参见

* class [Formatter](../formatter/)
* namespace [Aspose.Email.Tools.Logging](../../aspose.email.tools.logging/)
* assembly [Aspose.Email](../../)


