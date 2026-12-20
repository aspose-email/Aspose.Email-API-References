---
title: "PersonalStorage.ChangeMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。更改消息的属性"
type: docs
weight: 140
url: /zh/net/aspose.email.storage.pst/personalstorage/changemessage/
---
## PersonalStorage.ChangeMessage method

更改邮件的属性。

```csharp
public void ChangeMessage(string entryId, MapiPropertyCollection updatedProperties)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | 字符串 | 消息的条目 ID。 |
| updatedProperties | MapiPropertyCollection | 要设置的属性。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| NotImplementedException | PST 为 ANSI 格式，无法编辑。 |
| InvalidOperationException | PST 仅以只读方式打开。 |
| ArgumentNullException | *entryId* 为 `null` 或为空。 |
| ArgumentNullException | *updatedProperties* 为 `null`。 |
| InvalidOperationException | *entryId* 无效。 |

### 另请参见

* class [MapiPropertyCollection](../../../aspose.email.mapi/mapipropertycollection/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


