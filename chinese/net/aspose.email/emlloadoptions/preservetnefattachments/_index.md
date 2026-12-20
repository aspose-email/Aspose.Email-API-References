---
title: "EmlLoadOptions.PreserveTnefAttachments"
second_title: "Aspose.Email 的 .NET API 参考"
description: "EmlLoadOptions 属性。获取或设置一个值，指示是否将 TNEF 附件 winmail.dat 保持原样，而不是将其解码为文件。默认值为 false"
type: docs
weight: 20
url: /zh/net/aspose.email/emlloadoptions/preservetnefattachments/
---
## EmlLoadOptions.PreserveTnefAttachments property

获取或设置一个值，指示是否将 TNEF 附件 (winmail.dat) 保持原样而不解码为文件。默认值为 `false`。

```csharp
public bool PreserveTnefAttachments { get; set; }
```

## 备注

适用于 MIME 类型为 `application/ms-tnef` 的附件。当为 `false` 时，TNEF 附件携带的文件和正文会被提取到消息中。

### 另请参见

* class [EmlLoadOptions](../)
* namespace [Aspose.Email](../../emlloadoptions/)
* assembly [Aspose.Email](../../../)


