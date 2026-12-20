---
title: "类 SimpleFormatter"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Tools.Logging.SimpleFormatter 类。表示 IFormatter 接口的默认实现"
type: docs
weight: 19740
url: /zh/net/aspose.email.tools.logging/simpleformatter/
---
## SimpleFormatter class

表示 IFormatter 接口的默认实现。

```csharp
public sealed class SimpleFormatter : Formatter
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [SimpleFormatter](simpleformatter/#constructor)() | 创建一个新的 SimpleFormatter 实例。 |
| [SimpleFormatter](simpleformatter/#constructor_1)(string, string) | 创建一个新的 SimpleFormatter 实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [Footer](../../aspose.email.tools.logging/formatter/footer/) { get; } | 获取或设置页脚。 |
| virtual [Header](../../aspose.email.tools.logging/formatter/header/) { get; } | 获取或设置页眉。 |
| virtual [LogHeader](../../aspose.email.tools.logging/formatter/logheader/) { get; } | 获取或设置日志页眉 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [Format](../../aspose.email.tools.logging/simpleformatter/format/#format_1)(DateTime) | 格式化日期时间并返回要输出的字符串。 |
| override [Format](../../aspose.email.tools.logging/simpleformatter/format/#format)(LogEntry) | 格式化日志条目并返回要输出的字符串。 |

### 另请参见

* class [Formatter](../formatter/)
* namespace [Aspose.Email.Tools.Logging](../../aspose.email.tools.logging/)
* assembly [Aspose.Email](../../)


