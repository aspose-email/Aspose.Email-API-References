---
title: "FolderInfo.AddMessages"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FolderInfo 方法。批量向文件夹添加消息，这比逐个添加更快"
type: docs
weight: 160
url: /zh/net/aspose.email.storage.pst/folderinfo/addmessages/
---
## FolderInfo.AddMessages method

批量向文件夹添加消息，这比逐个添加更快。

```csharp
public void AddMessages(IEnumerable<MapiMessage> messages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | IEnumerable`1 | 要添加的消息。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| NotImplementedException | PST 为 ANSI 格式，无法编辑。 |

## 备注

对于每个添加的消息，都会触发 `MessageAdded` 事件并提供其条目 ID。

## 示例

此示例将目录中的所有 .msg 文件添加到收件箱，并打印每个添加的消息的条目 ID。

[C#]

```csharp
using (var pst = PersonalStorage.FromFile("archive.pst"))
{
    var inbox = pst.GetPredefinedFolder(StandardIpmFolder.Inbox);

    // 对每个批量添加的消息调用一次
    inbox.MessageAdded += (sender, e) => Console.WriteLine($"Added {e.EntryId}");

    // 在文件夹消费它们时，消息一次加载一个
    var messages = Directory.EnumerateFiles(@"C:\Messages", "*.msg")
        .Select(path => MapiMessage.Load(path));

    inbox.AddMessages(messages);
}
```

[Visual Basic]

```csharp
Using pst As PersonalStorage = PersonalStorage.FromFile("archive.pst")
    Dim inbox As FolderInfo = pst.GetPredefinedFolder(StandardIpmFolder.Inbox)

    ' Called once for every message added in bulk
    AddHandler inbox.MessageAdded, Sub(sender, e) Console.WriteLine($"Added {e.EntryId}")

    ' Messages are loaded one at a time while the folder consumes them
    Dim messages = Directory.EnumerateFiles("C:\Messages", "*.msg") _
        .Select(Function(path) MapiMessage.Load(path))

    inbox.AddMessages(messages)
End Using
```

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


