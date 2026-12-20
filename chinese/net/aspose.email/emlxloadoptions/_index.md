---
title: "类 EmlxLoadOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.EmlxLoadOptions 类。提供控制 MailMessage 实例如何从 EMLX 格式加载的选项。此类继承自 LoadOptions，专为 Apple Mail EMLX 文件格式设计。"
type: docs
weight: 16190
url: /zh/net/aspose.email/emlxloadoptions/
---
## EmlxLoadOptions class

提供控制如何从 EMLX 格式加载 [`MailMessage`](../mailmessage/) 实例的选项。此类继承自 [`LoadOptions`](../loadoptions/)，专为 Apple Mail EMLX 文件格式设计。

```csharp
public class EmlxLoadOptions : LoadOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [EmlxLoadOptions](emlxloadoptions/)() | 使用默认选项初始化 `EmlxLoadOptions` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [MessageFormat](../../aspose.email/loadoptions/messageformat/) { get; } | 获取此选项对象加载的格式，由其类决定：EML、MSG、MHTML、HTML 等。 |
| [PreferredTextEncoding](../../aspose.email/loadoptions/preferredtextencoding/) { get; set; } | 获取或设置用于主题和正文的编码，无论消息声明为何。默认值为 `null`：使用声明的编码。 |
| [PreserveEmbeddedMessageFormat](../../aspose.email/loadoptions/preserveembeddedmessageformat/) { get; set; } | 获取或设置一个值，指示加载时嵌入的消息是否保留其原始格式（EML 或 MSG）。默认值为 `false`。 |
| [RemoveSignature](../../aspose.email/loadoptions/removesignature/) { get; set; } | 获取或设置一个值，指示在加载已签名的消息时是否移除数字签名。 |

## 备注

使用此类配合 [`Load`](../mailmessage/load/) 加载 Apple Mail EMLX 文件。EMLX 格式被 macOS 和 iOS 设备上的 Apple Mail 使用。

### 另请参见

* class [LoadOptions](../loadoptions/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


