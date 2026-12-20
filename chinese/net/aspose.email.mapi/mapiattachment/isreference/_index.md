---
title: "MapiAttachment.IsReference"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiAttachment 属性。获取一个值，指示附件是作为引用存储，而不是嵌入在电子邮件中"
type: docs
weight: 90
url: /zh/net/aspose.email.mapi/mapiattachment/isreference/
---
## MapiAttachment.IsReference property

获取一个值，指示附件是作为引用存储，而不是嵌入在电子邮件中。

```csharp
public bool IsReference { get; }
```

### Property Value

`true` 表示附件作为引用存储；否则为 `false`。

## 备注

此属性根据 `PidTagAttachMethod` MAPI 属性确定附件是通过文件路径还是网页链接进行引用。以下值表示基于引用的附件：

* `0x00000002` - `afByReference`: The attachment is identified by a fully qualified file path, accessible to recipients with shared access to the file server.
* `0x00000004` - `afByReferenceOnly`: The attachment is identified solely by its fully qualified file path.
* `0x00000007` - `afByWebReference`: The attachment is identified by a web link, with the `PidNameAttachmentProviderType` specifying the web service API handling the attachment.

如果附件不符合这些条件，此属性返回 `false`。

### 另请参见

* class [MapiAttachment](../)
* namespace [Aspose.Email.Mapi](../../mapiattachment/)
* assembly [Aspose.Email](../../../)


