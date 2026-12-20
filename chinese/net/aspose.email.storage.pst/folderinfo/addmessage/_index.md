---
title: "FolderInfo.AddMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FolderInfo 方法。向文件夹添加一条消息"
type: docs
weight: 150
url: /zh/net/aspose.email.storage.pst/folderinfo/addmessage/
---
## FolderInfo.AddMessage method

向文件夹添加消息。

```csharp
public string AddMessage(MapiMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MapiMessage | 要添加的消息。 |

### 返回值

已添加消息的条目 ID。

### 异常

| 异常 | 条件 |
| --- | --- |
| NotImplementedException | PST 为 ANSI 格式，无法编辑。 |
| ArgumentNullException | *message* 为 `null`。 |
| InvalidOperationException | PST 仅以只读方式打开。 |
| NotImplementedException | 该文件是 Outlook 2013 或更高版本的 OST， 此方法无法编辑。 |

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


