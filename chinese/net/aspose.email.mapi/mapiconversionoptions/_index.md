---
title: "类 MapiConversionOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiConversionOptions 类。控制 MailMessage 如何转换为 MapiMessage 的选项。"
type: docs
weight: 17290
url: /zh/net/aspose.email.mapi/mapiconversionoptions/
---
## MapiConversionOptions class

控制 [`MailMessage`](../../aspose.email/mailmessage/) 如何转换为 [`MapiMessage`](../mapimessage/) 的选项。

```csharp
public class MapiConversionOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiConversionOptions](mapiconversionoptions/#constructor)() | 初始化一个产生 ANSI 消息的 `MapiConversionOptions` 类的新实例。 |
| [MapiConversionOptions](mapiconversionoptions/#constructor_1)(OutlookMessageFormat) | 初始化一个以指定格式产生消息的 `MapiConversionOptions` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| static [ASCIIFormat](../../aspose.email.mapi/mapiconversionoptions/asciiformat/) { get; } | 获取产生 ANSI（8 位）格式消息的新选项。 |
| static [UnicodeFormat](../../aspose.email.mapi/mapiconversionoptions/unicodeformat/) { get; } | 获取产生 Unicode 格式消息的新选项。 |
| [CustomProgressHandler](../../aspose.email.mapi/mapiconversionoptions/customprogresshandler/) { get; set; } | 获取或设置在转换过程中被调用的处理程序。 |
| [ForcedRtfBodyForAppointment](../../aspose.email.mapi/mapiconversionoptions/forcedrtfbodyforappointment/) { get; set; } | 获取或设置一个值，指示约会或会议请求是否从源消息的正文构建 RTF 正文。默认值为 `false`。 |
| [Format](../../aspose.email.mapi/mapiconversionoptions/format/) { get; set; } | 获取或设置生成消息的格式：Unicode 或 ANSI。默认是 ANSI。 |
| [PreserveEmbeddedMessageFormat](../../aspose.email.mapi/mapiconversionoptions/preserveembeddedmessageformat/) { get; set; } | 获取或设置一个值，指示嵌入的消息是否保持为 EML 格式而不是转换为 MSG。默认值为 `false`。 |
| [PreserveEmptyDates](../../aspose.email.mapi/mapiconversionoptions/preserveemptydates/) { get; set; } | 获取或设置一个值，指示是否保持创建和修改日期未设置。当为 `false`（默认）时，两者均设置为转换时间。 |
| [PreserveOriginalAddresses](../../aspose.email.mapi/mapiconversionoptions/preserveoriginaladdresses/) { get; set; } | 获取或设置一个值，指示地址是否保持与源消息完全相同，且不进行验证。默认值为 `false`。 |
| [PreserveOriginalDates](../../aspose.email.mapi/mapiconversionoptions/preserveoriginaldates/) { get; set; } | 获取或设置一个值，指示是否保留源消息的发送日期。当为 `false` 时，使用转换时间。默认值为 `true`。 |
| [RemoveSignature](../../aspose.email.mapi/mapiconversionoptions/removesignature/) { get; set; } | 获取或设置一个值，指示在转换期间是否从已签名的消息中移除数字签名。 |
| [UseBodyCompression](../../aspose.email.mapi/mapiconversionoptions/usebodycompression/) { get; set; } | 获取或设置一个值，指示 RTF 正文是否以压缩方式存储。默认值为 `false`。 |

## 备注

将实例传递给 [`FromMailMessage`](../mapimessage/frommailmessage/)。[`UnicodeFormat`](./unicodeformat/) 和 [`ASCIIFormat`](./asciiformat/) 返回针对两种 MSG 格式的现成选项。

## 示例

此示例将 EML 文件转换为 Unicode MSG 文件，并保留原始日期。

[C#]

```csharp
var eml = MailMessage.Load("message.eml");

var options = MapiConversionOptions.UnicodeFormat;
options.PreserveOriginalDates = true;

using (MapiMessage msg = MapiMessage.FromMailMessage(eml, options))
{
    msg.Save("message.msg");
}
```

[Visual Basic]

```csharp
Dim eml = MailMessage.Load("message.eml")

Dim options = MapiConversionOptions.UnicodeFormat
options.PreserveOriginalDates = True

Using msg As MapiMessage = MapiMessage.FromMailMessage(eml, options)
    msg.Save("message.msg")
End Using
```

### 另请参见

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


