---
title: "PersonalStorage.ExtractRecipients"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。读取消息的收件人，而无需加载整个消息"
type: docs
weight: 230
url: /zh/net/aspose.email.storage.pst/personalstorage/extractrecipients/
---
## ExtractRecipients(MessageInfo) {#extractrecipients}

在不加载整封邮件的情况下读取邮件的收件人。

```csharp
public MapiRecipientCollection ExtractRecipients(MessageInfo messageInfo)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageInfo | MessageInfo | 消息。 |

### 返回值

表示收件人集合的 [`MapiRecipientCollection`](../../../aspose.email.mapi/mapirecipientcollection/)。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *messageInfo* 为 `null`。 |
| InvalidOperationException | *messageInfo* 的条目 ID 为空。 |

### 另请参见

* class [MapiRecipientCollection](../../../aspose.email.mapi/mapirecipientcollection/)
* class [MessageInfo](../../messageinfo/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## ExtractRecipients(string) {#extractrecipients_1}

在不加载整封邮件的情况下读取邮件的收件人。

```csharp
public MapiRecipientCollection ExtractRecipients(string entryId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | 字符串 | 消息的条目 ID。 |

### 返回值

表示收件人集合的 [`MapiRecipientCollection`](../../../aspose.email.mapi/mapirecipientcollection/)。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *entryId* 为 `null` 或为空。 |
| InvalidOperationException | *entryId* 无效。 |

### 另请参见

* class [MapiRecipientCollection](../../../aspose.email.mapi/mapirecipientcollection/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


