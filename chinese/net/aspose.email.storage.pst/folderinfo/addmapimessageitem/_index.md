---
title: "FolderInfo.AddMapiMessageItem"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FolderInfo 方法。向文件夹添加消息、联系人、约会、会议、任务、笔记或日志项。"
type: docs
weight: 140
url: /zh/net/aspose.email.storage.pst/folderinfo/addmapimessageitem/
---
## FolderInfo.AddMapiMessageItem method

向文件夹添加消息、联系人、约会、会议、任务、笔记或日志项目。

```csharp
public string AddMapiMessageItem(IMapiMessageItem item)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 项目 | IMapiMessageItem | 要添加的项。 |

### 返回值

已添加项的条目 ID。

### 异常

| 异常 | 条件 |
| --- | --- |
| NotImplementedException | PST 为 ANSI 格式，无法编辑。 |
| ArgumentNullException | *item* 为 `null`。 |
| InvalidOperationException | PST 仅以只读方式打开。 |
| NotSupportedException | *item* 的消息类不是 IPM.Note、IPM.StickyNote、IPM.Contact、IPM.Activity、IPM.Appointment、IPM.Schedule.Meeting 或 IPM.Task。 |
| InvalidOperationException | *item* 的消息类与文件夹的容器类不匹配。 |

### 另请参见

* interface [IMapiMessageItem](../../../aspose.email.mapi/imapimessageitem/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


