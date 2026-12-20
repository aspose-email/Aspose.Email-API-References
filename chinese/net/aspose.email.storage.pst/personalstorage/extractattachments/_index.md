---
title: "PersonalStorage.ExtractAttachments"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。读取消息的附件，而无需加载整个消息"
type: docs
weight: 200
url: /zh/net/aspose.email.storage.pst/personalstorage/extractattachments/
---
## ExtractAttachments(MessageInfo) {#extractattachments}

在不加载整封邮件的情况下读取邮件的附件。

```csharp
public MapiAttachmentCollection ExtractAttachments(MessageInfo messageInfo)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageInfo | MessageInfo | 消息。 |

### 返回值

表示附件集合的 [`MapiAttachmentCollection`](../../../aspose.email.mapi/mapiattachmentcollection/)。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *messageInfo* 为 `null`。 |
| InvalidOperationException | *messageInfo* 的条目 ID 为空。 |

### 另请参见

* class [MapiAttachmentCollection](../../../aspose.email.mapi/mapiattachmentcollection/)
* class [MessageInfo](../../messageinfo/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## ExtractAttachments(string) {#extractattachments_1}

在不加载整封邮件的情况下读取邮件的附件。

```csharp
public MapiAttachmentCollection ExtractAttachments(string entryId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | 字符串 | 消息的条目 ID。 |

### 返回值

表示附件集合的 [`MapiAttachmentCollection`](../../../aspose.email.mapi/mapiattachmentcollection/)。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *entryId* 为 `null` 或为空。 |
| InvalidOperationException | *entryId* 无效。 |

### 另请参见

* class [MapiAttachmentCollection](../../../aspose.email.mapi/mapiattachmentcollection/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


