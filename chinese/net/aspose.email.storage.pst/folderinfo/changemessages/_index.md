---
title: "FolderInfo.ChangeMessages"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FolderInfo 方法。为文件夹中给定的消息设置指定的属性"
type: docs
weight: 200
url: /zh/net/aspose.email.storage.pst/folderinfo/changemessages/
---
## ChangeMessages(IEnumerable&lt;string&gt;, MapiPropertyCollection) {#changemessages_1}

在文件夹的给定邮件上设置指定的属性。

```csharp
public void ChangeMessages(IEnumerable<string> entryIdCollection, 
    MapiPropertyCollection updatedProperties)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryIdCollection | IEnumerable`1 | 要更改的消息的条目 ID。 |
| updatedProperties | MapiPropertyCollection | 要设置的属性。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| NotImplementedException | PST 为 ANSI 格式，无法编辑。 |
| InvalidOperationException | PST 仅以只读方式打开。 |
| ArgumentNullException | *entryIdCollection* 为 `null`。 |
| ArgumentNullException | *updatedProperties* 为 `null`。 |
| InvalidOperationException | 在 *entryIdCollection* 中的条目 ID 无效。 |

### 另请参见

* class [MapiPropertyCollection](../../../aspose.email.mapi/mapipropertycollection/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessages(MapiPropertyCollection) {#changemessages}

在文件夹的所有邮件上设置指定的属性。

```csharp
public void ChangeMessages(MapiPropertyCollection updatedProperties)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| updatedProperties | MapiPropertyCollection | 要设置的属性。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| NotImplementedException | PST 为 ANSI 格式，无法编辑。 |
| InvalidOperationException | PST 仅以只读方式打开。 |
| ArgumentNullException | *updatedProperties* 为 `null`。 |

### 另请参见

* class [MapiPropertyCollection](../../../aspose.email.mapi/mapipropertycollection/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


