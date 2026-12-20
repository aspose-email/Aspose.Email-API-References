---
title: "类 EmlSaveOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.EmlSaveOptions 类。提供用于控制 `MailMessage` 实例如何保存为 EML 和 EMLX 格式的选项。此类允许您自定义保存行为，以实现诸如嵌入消息格式保留、TNEF 处理、签名消息完整性和边界模板配置等功能。"
type: docs
weight: 16150
url: /zh/net/aspose.email/emlsaveoptions/
---
## EmlSaveOptions class

提供用于控制 [`MailMessage`](../mailmessage/) 实例如何保存为 EML 和 EMLX 格式的选项。此类允许您自定义保存行为，以实现诸如嵌入消息格式保留、TNEF 处理、签名消息完整性和边界模板配置等功能。

```csharp
public class EmlSaveOptions : SaveOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [EmlSaveOptions](emlsaveoptions/)(MailMessageSaveType) | 为指定的格式初始化 `EmlSaveOptions` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [BoundariesTemplate](../../aspose.email/emlsaveoptions/boundariestemplate/) { get; set; } | 获取或设置消息的 MIME 边界模板；`null`（默认）使用生成的边界。 |
| [CheckBodyContentEncoding](../../aspose.email/emlsaveoptions/checkbodycontentencoding/) { get; set; } | 获取或设置一个值，指示在保存之前是否检查 HTML 正文的编码。默认值为 `false`。 |
| [CustomProgressHandler](../../aspose.email/saveoptions/customprogresshandler/) { get; set; } | 获取或设置在保存过程中调用的处理程序。 |
| [FileCompatibilityMode](../../aspose.email/emlsaveoptions/filecompatibilitymode/) { get; set; } | 获取或设置保存时应用的转换，例如重新编码 TNEF 附件。默认值为 `FileCompatibilityMode.None`。 |
| [MailMessageSaveType](../../aspose.email/saveoptions/mailmessagesavetype/) { get; set; } | 获取或设置选项保存的格式。 |
| [PreserveEmbeddedMessageFormat](../../aspose.email/emlsaveoptions/preserveembeddedmessageformat/) { get; set; } | 获取或设置一个值，指示嵌入的消息是否保留其原始格式 (MSG)，而不是转换为 EML。默认值为 `false`。 |
| [PreserveSignedContent](../../aspose.email/emlsaveoptions/preservesignedcontent/) { get; set; } | 获取或设置一个值，指示签名消息是否完全按加载时的方式保存，以保持其签名有效。默认值为 `false`。 |

## 备注

使用此类与 [`Save`](../mailmessage/save/) 一起指定自定义保存选项。继承自 [`SaveOptions`](../saveoptions/)，并通过属性如 [`PreserveEmbeddedMessageFormat`](./preserveembeddedmessageformat/)、[`PreserveSignedContent`](./preservesignedcontent/) 和 [`BoundariesTemplate`](./boundariestemplate/) 添加针对 EML/EMLX 的特定配置。

## 示例

以下示例展示了如何加载并保存 EML 消息，同时保留嵌入的消息格式。

[C#]

```csharp
MailMessage mailMessage = MailMessage.Load("source.eml");
// 以保留嵌入消息格式的方式保存为 eml
EmlSaveOptions emlSaveOptions = new EmlSaveOptions(MailMessageSaveType.EmlFormat)
{
     PreserveEmbeddedMessageFormat = true
};
mailMessage.Save("target.eml", emlSaveOptions);
```

[Visual Basic]

```csharp
Dim mailMessage As MailMessage = MailMessage.Load("source.eml")

' Save as eml with preserved embedded message format
Dim emlSaveOptions As EmlSaveOptions = New EmlSaveOptions(MailMessageSaveType.EmlFormat) With {
       .PreserveEmbeddedMessageFormat = True
       }
		}
mailMessage.Save("target.eml", emlSaveOptions)
```

### 另请参见

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


