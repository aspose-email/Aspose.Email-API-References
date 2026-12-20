---
title: "MapiMessage.RemoveAttachments"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiMessage 方法。移除 MSG 文件中的所有附件，覆盖文件并返回已移除的附件。"
type: docs
weight: 490
url: /zh/net/aspose.email.mapi/mapimessage/removeattachments/
---
## MapiMessage.RemoveAttachments method

从 MSG 文件中删除所有附件，覆盖该文件，并返回已删除的附件。

```csharp
public static MapiAttachmentCollection RemoveAttachments(string path)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| path | 字符串 | MSG 文件的路径。 |

### 返回值

已移除的附件。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *path* 为 `null`。 |
| ArgumentException | *path* 为空。 |

## 示例

此示例从 MSG 文件中移除附件并将其保存到磁盘。

[C#]

```csharp
MapiAttachmentCollection attachments = MapiMessage.RemoveAttachments(@"c:\messages\message.msg");

foreach (MapiAttachment attachment in attachments)
{
    Console.WriteLine("Attachment: " + attachment.LongFileName);
    attachment.Save(Path.Combine(@"c:\attachments", attachment.LongFileName));
}
```

[Visual Basic]

```csharp
Dim attachments As MapiAttachmentCollection = MapiMessage.RemoveAttachments("c:\messages\message.msg")

For Each attachment As MapiAttachment In attachments
    Console.WriteLine("Attachment: " + attachment.LongFileName)
    attachment.Save(Path.Combine("c:\attachments", attachment.LongFileName))
Next
```

### 另请参见

* class [MapiAttachmentCollection](../../mapiattachmentcollection/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


