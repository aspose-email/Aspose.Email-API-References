---
title: "PersonalStorage.FindAndEnumerateSoftDeletedItems"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。查找软删除的消息并一次返回一条"
type: docs
weight: 240
url: /zh/net/aspose.email.storage.pst/personalstorage/findandenumeratesoftdeleteditems/
---
## PersonalStorage.FindAndEnumerateSoftDeletedItems method

查找软删除的邮件并一次返回一封。

```csharp
public IEnumerable<RestoredItemEntry> FindAndEnumerateSoftDeletedItems()
```

### 返回值

软删除的消息，每条都带有其所在文件夹的条目 ID。它们在枚举序列时从文件中读取。

## 备注

软删除的消息是已被删除但其数据仍保留在 PST 中的消息。

### 另请参见

* class [RestoredItemEntry](../../restoreditementry/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


