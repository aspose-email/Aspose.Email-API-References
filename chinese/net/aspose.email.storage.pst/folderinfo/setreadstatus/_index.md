---
title: "FolderInfo.SetReadStatus"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FolderInfo 方法。设置或清除 PST 文件中指定消息的已读状态。"
type: docs
weight: 370
url: /zh/net/aspose.email.storage.pst/folderinfo/setreadstatus/
---
## FolderInfo.SetReadStatus method

设置或清除 PST 文件中指定消息的 `Read` 状态。

```csharp
public void SetReadStatus(IList<string> messageEntryIds, bool isRead)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageEntryIds | IList`1 | 一个消息条目 ID 列表，用于标识需要更新已读状态的消息。 |
| isRead | 布尔 | `true` 表示将消息标记为已读；`false` 表示将消息标记为未读。 |

## 备注

此方法在不修改消息内容或其他属性的情况下，更新现有消息的已读/未读状态。

### 另请参见

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


