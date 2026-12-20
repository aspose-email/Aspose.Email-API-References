---
title: "OlmFolder.EnumerateMessages"
second_title: "Aspose.Email 的 .NET API 参考"
description: "OlmFolder 方法。公开支持遍历文件夹中消息的枚举器"
type: docs
weight: 70
url: /zh/net/aspose.email.storage.olm/olmfolder/enumeratemessages/
---
## EnumerateMessages() {#enumeratemessages}

公开枚举器，支持对文件夹中消息的迭代。

```csharp
public IEnumerable<OlmMessageInfo> EnumerateMessages()
```

### 返回值

IEnumerable，表示遍历文件夹中消息的枚举器。

### 另请参见

* class [OlmMessageInfo](../../olmmessageinfo/)
* class [OlmFolder](../)
* namespace [Aspose.Email.Storage.Olm](../../olmfolder/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessages(int, int) {#enumeratemessages_2}

公开枚举器，支持对文件夹中消息的迭代。

```csharp
public IEnumerable<OlmMessageInfo> EnumerateMessages(int startIndex, int count)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| startIndex | Int32 | 起始消息索引。 |
| 计数 | Int32 | 将检索的消息数量。 |

### 返回值

IEnumerable，表示遍历文件夹中消息的枚举器。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | 抛出异常，如果 startIndex 小于 0。 |
| ArgumentOutOfRangeException | 抛出异常，如果 startIndex 大于或等于文件夹包含的总消息数。 |

## 备注

如果 "count" 参数小于 0 或大于剩余的消息数，则返回剩余的消息数。

### 另请参见

* class [OlmMessageInfo](../../olmmessageinfo/)
* class [OlmFolder](../)
* namespace [Aspose.Email.Storage.Olm](../../olmfolder/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessages(MailQuery) {#enumeratemessages_1}

公开枚举器，支持对文件夹中消息的迭代。

```csharp
public IEnumerable<OlmMessageInfo> EnumerateMessages(MailQuery query)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 表示搜索查询。 |

### 返回值

IEnumerable，表示遍历文件夹中消息的枚举器。

### 另请参见

* class [OlmMessageInfo](../../olmmessageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [OlmFolder](../)
* namespace [Aspose.Email.Storage.Olm](../../olmfolder/)
* assembly [Aspose.Email](../../../)


