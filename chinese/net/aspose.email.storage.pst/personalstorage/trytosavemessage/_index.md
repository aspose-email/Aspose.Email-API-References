---
title: "PersonalStorage.TryToSaveMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。将消息保存到 Outlook MSG 格式的流中，尽可能保留可读取的损坏消息，而不是失败。"
type: docs
weight: 410
url: /zh/net/aspose.email.storage.pst/personalstorage/trytosavemessage/
---
## PersonalStorage.TryToSaveMessage method

将邮件以 Outlook MSG 格式保存到流中，尽可能保留可读取的损坏邮件内容，而不是失败。

```csharp
public SaveResult TryToSaveMessage(string entryId, Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | 字符串 | 消息的条目 ID。 |
| stream | Stream | 要写入的流。 |

### 返回值

一个 [`SaveResult`](../../saveresult/)，指示消息是完全保存还是部分保存，以及哪些属性无法读取。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *entryId* 为 `null` 或为空。 |
| ArgumentNullException | *stream* 为 `null`。 |

## 示例

此示例恢复受损收件箱中的消息，并报告仅部分保存的消息。

[C#]

```csharp
using (var pst = PersonalStorage.FromFile("damaged.pst", false))
{
    var inbox = pst.GetPredefinedFolder(StandardIpmFolder.Inbox);
    int count = 0;

    // 即使文件夹的消息列表受损，FindMessages 仍可工作。
    foreach (string entryId in pst.FindMessages(inbox.EntryIdString))
    {
        using (var stream = File.Create($"message_{++count}.msg"))
        {
            SaveResult result = pst.TryToSaveMessage(entryId, stream);
            if (result.Status != SaveStatus.Success)
            {
                Console.WriteLine($"message_{count}.msg: {result.Status}, " +
                                  $"{result.MissedProperties.Count} properties lost");
            }
        }
    }
}
```

[Visual Basic]

```csharp
Using pst As PersonalStorage = PersonalStorage.FromFile("damaged.pst", False)
    Dim inbox As FolderInfo = pst.GetPredefinedFolder(StandardIpmFolder.Inbox)
    Dim count As Integer = 0

    ' FindMessages works even when the message list of the folder is damaged
    For Each entryId As String In pst.FindMessages(inbox.EntryIdString)
        count += 1
        Using stream As FileStream = File.Create($"message_{count}.msg")
            Dim result As SaveResult = pst.TryToSaveMessage(entryId, stream)
            If result.Status <> SaveStatus.Success Then
                Console.WriteLine($"message_{count}.msg: {result.Status}, " &
                                  $"{result.MissedProperties.Count} properties lost")
            End If
        End Using
    Next
End Using
```

### 另请参见

* class [SaveResult](../../saveresult/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


