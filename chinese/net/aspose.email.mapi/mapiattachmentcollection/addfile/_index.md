---
title: "MapiAttachmentCollection.AddFile"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiAttachmentCollection 方法。从文件读取内容以添加新附件。文件名用作附件的显示名称"
type: docs
weight: 30
url: /zh/net/aspose.email.mapi/mapiattachmentcollection/addfile/
---
## AddFile(string) {#addfile}

添加一个从文件读取内容的新附件。文件名用作附件的显示名称。

```csharp
public MapiAttachment AddFile(string filePath)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要附加的文件路径。 |

### 返回值

新的 [`MapiAttachment`](../../mapiattachment/)。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果文件路径为 null 或为空，则抛出此异常。 |

## 备注

文件以读取模式打开并保持打开状态，直至拥有的消息被释放，因此必须释放该消息。内容从不完整复制到内存，这使得它成为附加大文件的合适方式。

### 另请参见

* class [MapiAttachment](../../mapiattachment/)
* class [MapiAttachmentCollection](../)
* namespace [Aspose.Email.Mapi](../../mapiattachmentcollection/)
* assembly [Aspose.Email](../../../)

---

## AddFile(string, string) {#addfile_1}

添加一个从文件读取内容的新附件。

```csharp
public MapiAttachment AddFile(string filePath, string displayName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要附加的文件路径。 |
| displayName | 字符串 | 在消息中显示的附件名称。 |

### 返回值

新的 [`MapiAttachment`](../../mapiattachment/)。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果文件路径为 null 或为空，则抛出此异常。 |

## 备注

文件以读取模式打开并保持打开状态，直至拥有的消息被释放，因此必须释放该消息。

### 另请参见

* class [MapiAttachment](../../mapiattachment/)
* class [MapiAttachmentCollection](../)
* namespace [Aspose.Email.Mapi](../../mapiattachmentcollection/)
* assembly [Aspose.Email](../../../)


