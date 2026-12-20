---
title: "EmlSaveOptions.PreserveSignedContent"
second_title: "Aspose.Email 的 .NET API 参考"
description: "EmlSaveOptions 属性。获取或设置一个值，指示是否将已签名的消息完全按加载时的状态保存，以保持其签名有效。默认值为 false"
type: docs
weight: 60
url: /zh/net/aspose.email/emlsaveoptions/preservesignedcontent/
---
## EmlSaveOptions.PreserveSignedContent property

获取或设置一个值，指示签名消息是否完全按加载时的方式保存，以保持其签名有效。默认值为 `false`。

```csharp
public bool PreserveSignedContent { get; set; }
```

## 备注

该属性仅对已签名的消息有意义，对未签名的消息没有影响。此属性旨在处理某些由其他客户端生成的、带有分离签名的复杂已签名消息，由于实现差异导致 Aspose.Email 无法完全复制其 MIME 内容生成。若在保存此类消息时不使用 PreserveSignedContent，保存的消息中的签名将失效。某些简单的消息以及带有附加签名的消息在不使用此属性的情况下也能正确保存。

### 另请参见

* class [EmlSaveOptions](../)
* namespace [Aspose.Email](../../emlsaveoptions/)
* assembly [Aspose.Email](../../../)


