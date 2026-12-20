---
title: "类 ItemMovedEventArgs"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Storage.Pst.ItemMovedEventArgs 类。提供 ItemMoved 事件的数据"
type: docs
weight: 19270
url: /zh/net/aspose.email.storage.pst/itemmovedeventargs/
---
## ItemMovedEventArgs class

提供 [`ItemMoved`](../folderinfo/itemmoved/) 事件的数据。

```csharp
public class ItemMovedEventArgs : EventArgs
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ItemMovedEventArgs](itemmovedeventargs/#constructor)(FolderInfo) | 初始化 `ItemMovedEventArgs` 类的新实例，用于已移动的文件夹。 |
| [ItemMovedEventArgs](itemmovedeventargs/#constructor_1)(MessageInfo) | 初始化 `ItemMovedEventArgs` 类的新实例，用于已移动的邮件。 |
| [ItemMovedEventArgs](itemmovedeventargs/#constructor_2)(string, MapiPropertyCollection) | 初始化 `ItemMovedEventArgs` 类的新实例，用于通过其条目 ID 和属性指定的项目。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [DestinationFolder](../../aspose.email.storage.pst/itemmovedeventargs/destinationfolder/) { get; } | 获取项目被移动到的文件夹。 |
| [EntryId](../../aspose.email.storage.pst/itemmovedeventargs/entryid/) { get; } | 获取已移动项目的条目 ID。 |
| [IsFolder](../../aspose.email.storage.pst/itemmovedeventargs/isfolder/) { get; } | 获取指示已移动项目是否为文件夹的值。 |
| [IsMessage](../../aspose.email.storage.pst/itemmovedeventargs/ismessage/) { get; } | 获取指示已移动项目是否为邮件的值。 |
| [ItemProperties](../../aspose.email.storage.pst/itemmovedeventargs/itemproperties/) { get; } | 获取已移动项目的属性。 |

### 另请参见

* namespace [Aspose.Email.Storage.Pst](../../aspose.email.storage.pst/)
* assembly [Aspose.Email](../../)


