---
title: "MboxStorageReader.EnumerateMessageInfo"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MboxStorageReader 方法。公开支持遍历存储中消息的枚举器。"
type: docs
weight: 90
url: /zh/net/aspose.email.storage.mbox/mboxstoragereader/enumeratemessageinfo/
---
## EnumerateMessageInfo() {#enumeratemessageinfo}

公开枚举器，支持遍历存储中的消息。

```csharp
public IEnumerable<MboxMessageInfo> EnumerateMessageInfo()
```

### 返回值

IEnumerable，表示遍历存储中消息的枚举器。

### 另请参见

* class [MboxMessageInfo](../../mboxmessageinfo/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessageInfo(MailQuery) {#enumeratemessageinfo_1}

枚举与指定查询匹配的消息信息。

```csharp
public IEnumerable<MboxMessageInfo> EnumerateMessageInfo(MailQuery query)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query | MailQuery | 用于过滤消息的 [`MailQuery`](../../../aspose.email.tools.search/mailquery/)。 |

### 返回值

一个可枚举的集合，包含匹配指定查询的 [`MboxMessageInfo`](../../mboxmessageinfo/) 实例。如果没有匹配的消息，集合可能为空。

### 另请参见

* class [MboxMessageInfo](../../mboxmessageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessageInfo(int, int) {#enumeratemessageinfo_2}

枚举指定数量的消息信息条目，从给定索引开始。

```csharp
public IEnumerable<MboxMessageInfo> EnumerateMessageInfo(int startIndex, int count)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| startIndex | Int32 | 要检索的第一条消息的零基索引。如果 *startIndex* 大于或等于项目总数，将抛出 ArgumentOutOfRangeException。 |
| 计数 | Int32 | 要检索的消息信息条目的最大数量。如果设置为 -1，则读取从起始索引开始的所有消息。 |

### 返回值

一个可枚举的集合，包含从指定索引开始的 [`MboxMessageInfo`](../../mboxmessageinfo/) 实例。如果在指定范围内没有消息，集合可能为空。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | 当 *startIndex* 大于或等于可用消息的总数时抛出。 |

### 另请参见

* class [MboxMessageInfo](../../mboxmessageinfo/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)


