---
title: "类 MailPrinter"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Printing.MailPrinter 类。表示用于邮件的打印机。"
type: docs
weight: 20130
url: /zh/net/aspose.email.printing/mailprinter/
---
## MailPrinter class

表示用于邮件的打印机。

```csharp
public sealed class MailPrinter : IPrintSettingsProvider
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MailPrinter](mailprinter/#constructor)() | 使用 A4 纸张设置页面大小并为所有边设置 0.5 英寸边距，初始化 `MailPrinter` 类的新实例。 |
| [MailPrinter](mailprinter/#constructor_1)(IPrintSettingsProvider) | 使用给定的设置提供程序，初始化 `MailPrinter` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [CultureName](../../aspose.email.printing/mailprinter/culturename/) { get; set; } | 获取或设置语言名称，格式为 languagecode2-country/regioncode2。 |
| [DpiX](../../aspose.email.printing/mailprinter/dpix/) { get; set; } | 获取或设置水平 DPI。 |
| [DpiY](../../aspose.email.printing/mailprinter/dpiy/) { get; set; } | 获取或设置垂直 DPI。 |
| [FormattingFlags](../../aspose.email.printing/mailprinter/formattingflags/) { get; set; } | 获取或设置打印机选项。 |
| [MarginBottom](../../aspose.email.printing/mailprinter/marginbottom/) { get; set; } | 获取或设置底部边距。 |
| [MarginLeft](../../aspose.email.printing/mailprinter/marginleft/) { get; set; } | 获取或设置左侧边距。 |
| [MarginRight](../../aspose.email.printing/mailprinter/marginright/) { get; set; } | 获取或设置右侧边距。 |
| [MarginTop](../../aspose.email.printing/mailprinter/margintop/) { get; set; } | 获取或设置顶部边距。 |
| [PageHeight](../../aspose.email.printing/mailprinter/pageheight/) { get; set; } | 获取或设置页面高度。 |
| [PageUnit](../../aspose.email.printing/mailprinter/pageunit/) { get; set; } | 获取或设置页面单位。 |
| [PageWidth](../../aspose.email.printing/mailprinter/pagewidth/) { get; set; } | 获取或设置页面的宽度。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Print](../../aspose.email.printing/mailprinter/print/#print)(MailMessage, Stream, PrintFormat) | 使用所需的格式打印指定的消息对象。 |
| [Print](../../aspose.email.printing/mailprinter/print/#print_1)(MailMessage, string, PrintFormat) | 使用所需的格式打印指定的消息对象。 |
| [Print](../../aspose.email.printing/mailprinter/print/#print_2)(MapiMessage, Stream, PrintFormat) | 使用所需的格式打印指定的 MSG 对象。 |
| [Print](../../aspose.email.printing/mailprinter/print/#print_3)(MapiMessage, string, PrintFormat) | 使用所需的格式打印指定的 MSG 对象。 |

### 另请参见

* interface [IPrintSettingsProvider](../iprintsettingsprovider/)
* namespace [Aspose.Email.Printing](../../aspose.email.printing/)
* assembly [Aspose.Email](../../)


