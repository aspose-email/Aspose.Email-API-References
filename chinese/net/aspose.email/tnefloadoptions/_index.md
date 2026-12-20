---
title: "类 TnefLoadOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.TnefLoadOptions 类。提供控制如何从 TNEF（传输中立封装格式）加载 MailMessage 实例的选项。此类主要用于处理可能包含富文本格式和嵌入对象的 Microsoft Outlook TNEF 附件 winmail.dat。"
type: docs
weight: 19560
url: /zh/net/aspose.email/tnefloadoptions/
---
## TnefLoadOptions class

提供控制如何从 TNEF（传输中立封装格式）加载 [`MailMessage`](../mailmessage/) 实例的选项。此类主要用于处理可能包含富文本格式和嵌入对象的 Microsoft Outlook TNEF 附件（winmail.dat）。

```csharp
public class TnefLoadOptions : LoadOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [TnefLoadOptions](tnefloadoptions/)() | 使用默认选项初始化 `TnefLoadOptions` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [MessageFormat](../../aspose.email/loadoptions/messageformat/) { get; } | 获取此选项对象加载的格式，由其类决定：EML、MSG、MHTML、HTML 等。 |
| [PreferredTextEncoding](../../aspose.email/loadoptions/preferredtextencoding/) { get; set; } | 获取或设置用于主题和正文的编码，无论消息声明为何。默认值为 `null`：使用声明的编码。 |
| [PreserveEmbeddedMessageFormat](../../aspose.email/loadoptions/preserveembeddedmessageformat/) { get; set; } | 获取或设置一个值，指示加载时嵌入的消息是否保留其原始格式（EML 或 MSG）。默认值为 `false`。 |
| [RemoveSignature](../../aspose.email/loadoptions/removesignature/) { get; set; } | 获取或设置一个值，指示在加载已签名的消息时是否移除数字签名。 |

## 备注

使用此类与 [`Load`](../mailmessage/load/) 一起加载 TNEF 数据。TNEF 是 Outlook 用于封装富文本消息和附件的专有 Microsoft 格式。当从 Outlook 向非 Outlook 客户端发送电子邮件时，通常会在 winmail.dat 附件中遇到 TNEF 格式。

### 另请参见

* class [LoadOptions](../loadoptions/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


