---
title: "类 LoadOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.LoadOptions 类。作为从各种电子邮件格式（EML、EMLX、HTML、MHTML 等）加载 MailMessage 时的格式特定选项的抽象基类。此类提供诸如文本编码、嵌入消息格式保留和签名处理等通用配置属性。"
type: docs
weight: 16540
url: /zh/net/aspose.email/loadoptions/
---
## LoadOptions class

作为从各种电子邮件格式（EML、EMLX、HTML、MHTML 等）加载 [`MailMessage`](../mailmessage/) 时的格式特定选项的抽象基类。此类提供诸如文本编码、嵌入消息格式保留和签名处理等通用配置属性。

```csharp
public abstract class LoadOptions
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [MessageFormat](../../aspose.email/loadoptions/messageformat/) { get; } | 获取此选项对象加载的格式，由其类决定：EML、MSG、MHTML、HTML 等。 |
| [PreferredTextEncoding](../../aspose.email/loadoptions/preferredtextencoding/) { get; set; } | 获取或设置用于主题和正文的编码，无论消息声明为何。默认值为 `null`：使用声明的编码。 |
| [PreserveEmbeddedMessageFormat](../../aspose.email/loadoptions/preserveembeddedmessageformat/) { get; set; } | 获取或设置一个值，指示加载时嵌入的消息是否保留其原始格式（EML 或 MSG）。默认值为 `false`。 |
| [RemoveSignature](../../aspose.email/loadoptions/removesignature/) { get; set; } | 获取或设置一个值，指示在加载已签名的消息时是否移除数字签名。 |

## 备注

此类旨在被具体的格式特定类（如 [`EmlLoadOptions`](../emlloadoptions/)、[`EmlxLoadOptions`](../emlxloadoptions/)、[`HtmlLoadOptions`](../htmlloadoptions/)）继承。请勿直接实例化此类。使用格式特定的子类来访问格式特定的加载选项。

### 另请参见

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


