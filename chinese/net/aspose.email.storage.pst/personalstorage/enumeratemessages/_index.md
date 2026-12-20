---
title: "PersonalStorage.EnumerateMessages"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。枚举具有指定条目 ID 的文件夹中的消息"
type: docs
weight: 190
url: /zh/net/aspose.email.storage.pst/personalstorage/enumeratemessages/
---
## EnumerateMessages(string) {#enumeratemessages}

枚举具有指定条目 ID 的文件夹中的邮件。

```csharp
public IEnumerable<MessageInfo> EnumerateMessages(string entryId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | 字符串 | 文件夹的条目 ID。 |

### 返回值

关于这些消息的信息。它们在枚举序列时从文件中读取。

### 另请参见

* class [MessageInfo](../../messageinfo/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessages(string, int, int) {#enumeratemessages_1}

枚举具有指定条目 ID 的文件夹中一定范围的邮件。

```csharp
public IEnumerable<MessageInfo> EnumerateMessages(string entryId, int startIndex, int count)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | 字符串 | 文件夹的条目 ID。 |
| startIndex | Int32 | 要返回的第一条消息的零基索引。 |
| 计数 | Int32 | 要返回的最大消息数。 |

### 返回值

关于这些消息的信息。它们在枚举序列时从文件中读取。

### 另请参见

* class [MessageInfo](../../messageinfo/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


