---
title: "MsgLoadOptions.DeferAttachmentContent"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MsgLoadOptions 属性。获取或设置一个值，指示是否在需要时读取附件内容，而不是在加载消息时将其全部加载到内存中。默认值为 false。"
type: docs
weight: 20
url: /zh/net/aspose.email/msgloadoptions/deferattachmentcontent/
---
## MsgLoadOptions.DeferAttachmentContent property

获取或设置一个值，指示是否在需要时读取附件内容，而不是在加载消息时将其加载到内存中。默认值为 false。

```csharp
public bool DeferAttachmentContent { get; set; }
```

## 备注

这使得加载消息所需的内存与附件大小无关，对于包含大附件的邮件尤为重要。

在消息被释放之前，源必须保持可读。对于基于文件的 [`Load`](../../../aspose.email.mapi/mapimessage/load/) 重载，库会保持文件打开并在 Dispose 时关闭，因此必须释放消息。对于基于流的重载，调用方保持流打开。若在源已关闭后读取附件内容会抛出异常。

仍然支持将消息保存回其加载的文件：内容会先被实体化，因为源文件不能同时读取和覆盖。

### 另请参见

* class [MsgLoadOptions](../)
* namespace [Aspose.Email](../../msgloadoptions/)
* assembly [Aspose.Email](../../../)


