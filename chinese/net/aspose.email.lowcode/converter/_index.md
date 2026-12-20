---
title: "类 Converter"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.LowCode.Converter 类。提供将电子邮件消息在各种格式之间转换的功能，例如 EML、MSG、HTML、MHT 和 MHTML。"
type: docs
weight: 16550
url: /zh/net/aspose.email.lowcode/converter/
---
## Converter class

提供将电子邮件消息在各种格式之间转换的功能，例如 EML、MSG、HTML、MHT 和 MHTML。

```csharp
public class Converter
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Converter](converter/)() | 默认构造函数。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [Convert](../../aspose.email.lowcode/converter/convert/)(Stream, string, IOutputHandler, string) | 根据文件扩展名检测电子邮件文件类型，并委托给相应的转换器。 |
| static [ConvertEmlOrMsg](../../aspose.email.lowcode/converter/convertemlormsg/)(Stream, string, IOutputHandler, string) | 如果电子邮件文件尚未处于该格式，则将其转换为指定格式。 |
| static [ConvertToEml](../../aspose.email.lowcode/converter/converttoeml/)(Stream, string, IOutputHandler) | 将电子邮件消息转换为 EML 格式。 |
| static [ConvertToHtml](../../aspose.email.lowcode/converter/converttohtml/)(Stream, string, IOutputHandler) | 将电子邮件消息转换为 HTML 格式。 |
| static [ConvertToMht](../../aspose.email.lowcode/converter/converttomht/)(Stream, string, IOutputHandler) | 将电子邮件消息转换为 MHT 格式。 |
| static [ConvertToMhtml](../../aspose.email.lowcode/converter/converttomhtml/)(Stream, string, IOutputHandler) | 将电子邮件消息转换为 MHTML 格式。 |
| static [ConvertToMsg](../../aspose.email.lowcode/converter/converttomsg/)(Stream, string, IOutputHandler) | 将电子邮件消息转换为 MSG 格式。 |

## 备注

此类使用可插拔的 [`IOutputHandler`](../ioutputhandler/) 接口来支持灵活的输出目标，例如将文件写入磁盘、内存或云存储。支持的输入格式：- .eml - .msg 支持的输出格式：- eml - msg - html - mht - mhtml

## 示例

```csharp
using var input = File.OpenRead("inbox/email.eml");
var outputHandler = new FolderOutputHandler("C:\\ConvertedEmails");
await Converter.Convert(input, "email.eml", outputHandler, "html");
```

### 另请参见

* namespace [Aspose.Email.LowCode](../../aspose.email.lowcode/)
* assembly [Aspose.Email](../../)


