---
title: "InlineAttachmentExtractor.EnumerateMsoPackage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "InlineAttachmentExtractor 方法。读取 MSO 包并返回其包含的文件"
type: docs
weight: 10
url: /zh/net/aspose.email.mapi/inlineattachmentextractor/enumeratemsopackage/
---
## InlineAttachmentExtractor.EnumerateMsoPackage method

读取 MSO 包并返回其包含的文件。

```csharp
public static IDictionary<string, byte[]> EnumerateMsoPackage(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 包的内容，例如 `oledata.mso` 附件。 |

### 返回值

包的文件：键是文件的标识符，消息正文使用它进行引用，值是文件的内容。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| InvalidDataException | *stream* 不包含有效的 MSO 包。 |

## 备注

在评估模式下，仅提取包中的第一个文件。

### 另请参见

* class [InlineAttachmentExtractor](../)
* namespace [Aspose.Email.Mapi](../../inlineattachmentextractor/)
* assembly [Aspose.Email](../../../)


