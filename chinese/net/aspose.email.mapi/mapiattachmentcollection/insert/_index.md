---
title: "MapiAttachmentCollection.Insert"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiAttachmentCollection 方法。在指定位置插入附件"
type: docs
weight: 40
url: /zh/net/aspose.email.mapi/mapiattachmentcollection/insert/
---
## Insert(int, MapiAttachment) {#insert}

在指定位置插入附件。

```csharp
public void Insert(int index, MapiAttachment item)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 索引 | Int32 | 要插入的位置（从零开始计数）。 |
| 项目 | MapiAttachment | 要插入的附件。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | *index* 小于零或大于附件数量。 |

### 另请参见

* class [MapiAttachment](../../mapiattachment/)
* class [MapiAttachmentCollection](../)
* namespace [Aspose.Email.Mapi](../../mapiattachmentcollection/)
* assembly [Aspose.Email](../../../)

---

## Insert(int, string, MapiMessage) {#insert_2}

在指定位置将消息作为嵌入式附件插入。

```csharp
public void Insert(int index, string name, MapiMessage msg)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 索引 | Int32 | 要插入的位置（从零开始计数）。 |
| 名称 | 字符串 | 附件的名称。 |
| msg | MapiMessage | 要附加的消息。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *msg* 为 `null`。 |

### 另请参见

* class [MapiMessage](../../mapimessage/)
* class [MapiAttachmentCollection](../)
* namespace [Aspose.Email.Mapi](../../mapiattachmentcollection/)
* assembly [Aspose.Email](../../../)


