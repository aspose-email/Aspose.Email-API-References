---
title: "PersonalStorage.DeleteItem"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。根据其 entry ID 删除消息或文件夹。"
type: docs
weight: 170
url: /zh/net/aspose.email.storage.pst/personalstorage/deleteitem/
---
## PersonalStorage.DeleteItem method

通过其条目 ID 删除邮件或文件夹。

```csharp
public void DeleteItem(string entryId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | 字符串 | 要删除的项的 entry ID。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| NotImplementedException | PST 为 ANSI 格式，无法编辑。 |
| ArgumentNullException | *entryId* 为 `null`。 |
| InvalidOperationException | *entryId* 标识根文件夹，根文件夹不能被删除。 |

### 另请参见

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


