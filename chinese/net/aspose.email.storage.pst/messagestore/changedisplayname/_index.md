---
title: "MessageStore.ChangeDisplayName"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MessageStore 方法。更改 PST 的显示名称。"
type: docs
weight: 40
url: /zh/net/aspose.email.storage.pst/messagestore/changedisplayname/
---
## MessageStore.ChangeDisplayName method

更改 PST 的显示名称。

```csharp
public void ChangeDisplayName(string newName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| newName | 字符串 | 新的显示名称。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *newName* 为 `null` 或为空。 |
| NotImplementedException | PST 为 ANSI 格式，无法编辑。 |
| InvalidOperationException | 消息存储没有可更改的显示名称属性。 |

### 另请参见

* class [MessageStore](../)
* namespace [Aspose.Email.Storage.Pst](../../messagestore/)
* assembly [Aspose.Email](../../../)


