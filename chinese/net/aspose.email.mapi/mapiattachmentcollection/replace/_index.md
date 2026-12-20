---
title: "MapiAttachmentCollection.Replace"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiAttachmentCollection 方法。将指定位置的附件替换为嵌入的消息"
type: docs
weight: 70
url: /zh/net/aspose.email.mapi/mapiattachmentcollection/replace/
---
## MapiAttachmentCollection.Replace method

用嵌入式消息替换指定位置的附件。

```csharp
public void Replace(int index, string name, MapiMessage msg)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 索引 | Int32 | 要替换的附件的零基位置。 |
| 名称 | 字符串 | 新附件的名称。 |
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


