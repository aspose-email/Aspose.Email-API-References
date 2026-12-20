---
title: "FolderInfo.UpdateMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FolderInfo 方法。使用指定的条目 ID 更新消息。"
type: docs
weight: 380
url: /zh/net/aspose.email.storage.pst/folderinfo/updatemessage/
---
## FolderInfo.UpdateMessage method

使用指定的条目 ID 更新消息。

```csharp
public void UpdateMessage(string entryId, MapiMessageItemBase updatedMessage)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | 字符串 | 要更新的消息的条目 ID。 |
| updatedMessage | MapiMessageItemBase | 包含新内容的消息。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| NotImplementedException | PST 为 ANSI 格式，无法编辑。 |
| InvalidOperationException | PST 仅以只读方式打开。 |
| ArgumentNullException | *entryId* 为 `null` 或为空。 |
| ArgumentNullException | *updatedMessage* 为 `null`。 |
| InvalidOperationException | *entryId* 无效。 |
| NotImplementedException | 该文件是 Outlook 2013 或更高版本的 OST， 此方法无法编辑。 |

### 另请参见

* class [MapiMessageItemBase](../../../aspose.email.mapi/mapimessageitembase/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


