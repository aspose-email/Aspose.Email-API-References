---
title: "MailConversionOptions.PreserveEmbeddedMessageFormat"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MailConversionOptions 属性。获取或设置一个值，指示嵌入的消息是否保持 MSG 格式而不转换为 EML。默认值为 false。"
type: docs
weight: 40
url: /zh/net/aspose.email.mapi/mailconversionoptions/preserveembeddedmessageformat/
---
## MailConversionOptions.PreserveEmbeddedMessageFormat property

获取或设置一个值，指示嵌入的消息是否保持 MSG 格式而不是转换为 EML。默认值为 `false`。

```csharp
public bool PreserveEmbeddedMessageFormat { get; set; }
```

## 备注

通常，嵌入的消息与底层消息具有相同的格式（EML 或 MSG）。默认情况下，在 MSG 与 EML 之间相互转换时，嵌入的消息也会转换为目标格式。将该属性设置为 true 可保留嵌入消息的原始格式。

### 另请参见

* class [MailConversionOptions](../)
* namespace [Aspose.Email.Mapi](../../mailconversionoptions/)
* assembly [Aspose.Email](../../../)


