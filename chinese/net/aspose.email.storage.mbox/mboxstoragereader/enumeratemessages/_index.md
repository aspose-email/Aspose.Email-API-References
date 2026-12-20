---
title: "MboxStorageReader.EnumerateMessages"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MboxStorageReader 方法。公开支持遍历存储中消息的枚举器。"
type: docs
weight: 100
url: /zh/net/aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/
---
## EnumerateMessages() {#enumeratemessages}

公开枚举器，支持遍历存储中的消息。

```csharp
public IEnumerable<MailMessage> EnumerateMessages()
```

### 返回值

IEnumerable，表示遍历存储中消息的枚举器。

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessages(MailQuery) {#enumeratemessages_4}

枚举与指定查询匹配的邮件消息。

```csharp
public IEnumerable<MailMessage> EnumerateMessages(MailQuery query)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query | MailQuery | 用于过滤消息的 [`MailQuery`](../../../aspose.email.tools.search/mailquery/)。 |

### 返回值

一个可枚举的集合，包含匹配指定查询的 [`MailMessage`](../../../aspose.email/mailmessage/) 实例。如果没有匹配的消息，集合可能为空。

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessages(int, int) {#enumeratemessages_5}

枚举指定数量的邮件消息，从给定索引开始。

```csharp
public IEnumerable<MailMessage> EnumerateMessages(int startIndex, int count)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| startIndex | Int32 | 要检索的第一条消息的零基索引。如果 *startIndex* 大于或等于项目总数，将抛出 ArgumentOutOfRangeException。 |
| 计数 | Int32 | 要检索的最大消息数。如果设置为 -1，则读取从起始索引起的所有消息。 |

### 返回值

一个可枚举的集合，包含从指定索引开始的 [`MailMessage`](../../../aspose.email/mailmessage/) 实例。如果在指定范围内没有消息，集合可能为空。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | 当 *startIndex* 大于或等于可用消息的总数时抛出。 |

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessages(EmlLoadOptions) {#enumeratemessages_1}

公开枚举器，支持遍历存储中的消息。

```csharp
public IEnumerable<MailMessage> EnumerateMessages(EmlLoadOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| options | EmlLoadOptions | 在从 Mbox 存储读取消息时指定 [`EmlLoadOptions`](../../../aspose.email/emlloadoptions/)。 |

### 返回值

IEnumerable，表示遍历存储中消息的枚举器。

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [EmlLoadOptions](../../../aspose.email/emlloadoptions/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessages(EmlLoadOptions, MailQuery) {#enumeratemessages_2}

使用提供的加载选项，枚举与指定查询匹配的邮件消息。

```csharp
public IEnumerable<MailMessage> EnumerateMessages(EmlLoadOptions options, MailQuery query)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| options | EmlLoadOptions | 指定 EML 读取方式的 [`EmlLoadOptions`](../../../aspose.email/emlloadoptions/)。 |
| query | MailQuery | 用于过滤消息的 [`MailQuery`](../../../aspose.email.tools.search/mailquery/)。 |

### 返回值

一个可枚举的集合，包含匹配指定查询的 [`MailMessage`](../../../aspose.email/mailmessage/) 实例。如果没有匹配的消息，集合可能为空。

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [EmlLoadOptions](../../../aspose.email/emlloadoptions/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessages(EmlLoadOptions, int, int) {#enumeratemessages_3}

使用提供的加载选项，枚举指定数量的邮件消息，从给定索引开始。

```csharp
public IEnumerable<MailMessage> EnumerateMessages(EmlLoadOptions options, int startIndex, int count)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| options | EmlLoadOptions | 指定 EML 文件加载方式的 [`EmlLoadOptions`](../../../aspose.email/emlloadoptions/)。 |
| startIndex | Int32 | 要检索的第一条消息的零基索引。如果 *startIndex* 大于或等于项目总数，将抛出 ArgumentOutOfRangeException。 |
| 计数 | Int32 | 要检索的最大消息数。如果设置为 -1，则读取从起始索引起的所有消息。 |

### 返回值

一个可枚举的集合，包含从指定索引开始的 [`MailMessage`](../../../aspose.email/mailmessage/) 实例。如果在指定范围内没有消息，集合可能为空。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | 当 *startIndex* 大于或等于可用消息的总数时抛出。 |

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [EmlLoadOptions](../../../aspose.email/emlloadoptions/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)


