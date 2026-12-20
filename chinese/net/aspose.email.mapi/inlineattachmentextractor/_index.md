---
title: "类 InlineAttachmentExtractor"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.InlineAttachmentExtractor 类。提取打包在 MSO 包中的文件，例如 Outlook 在包含嵌入图像或对象的邮件中添加的 oledata.mso 附件。"
type: docs
weight: 16750
url: /zh/net/aspose.email.mapi/inlineattachmentextractor/
---
## InlineAttachmentExtractor class

提取打包在 MSO 包中的文件，例如 Outlook 在包含嵌入图像或对象的邮件中添加的 `oledata.mso` 附件。

```csharp
public static class InlineAttachmentExtractor
```

## 方法

| 名称 | 描述 |
| --- | --- |
| static [EnumerateMsoPackage](../../aspose.email.mapi/inlineattachmentextractor/enumeratemsopackage/)(Stream) | 读取 MSO 包并返回其包含的文件。 |

## 示例

此示例查找消息的 `oledata.mso` 附件并保存其中的每个文件。

[C#]

```csharp
var msg = MapiMessage.Load("message.msg");

foreach (var attachment in msg.Attachments)
{
    if (attachment.LongFileName != "oledata.mso")
        continue;

    using (Stream package = attachment.OpenRead())
    {
        IDictionary<string, byte[]> files = InlineAttachmentExtractor.EnumerateMsoPackage(package);
        foreach (var file in files)
        {
            // 键是消息正文用于引用文件的标识符
            File.WriteAllBytes(Path.Combine("output", file.Key), file.Value);
        }
    }
}
```

[Visual Basic]

```csharp
Dim msg = MapiMessage.Load("message.msg")

For Each attachment In msg.Attachments
    If attachment.LongFileName <> "oledata.mso" Then Continue For

    Using package As Stream = attachment.OpenRead()
        Dim files As IDictionary(Of String, Byte()) = InlineAttachmentExtractor.EnumerateMsoPackage(package)
        For Each file In files
            ' the key is the identifier the message body uses to refer to the file
            System.IO.File.WriteAllBytes(Path.Combine("output", file.Key), file.Value)
        Next
    End Using
Next
```

### 另请参见

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


