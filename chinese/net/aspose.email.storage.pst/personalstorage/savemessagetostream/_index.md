---
title: "PersonalStorage.SaveMessageToStream"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。将消息保存到 Outlook MSG 格式的流中，而无需将其加载到 MapiMessage 中"
type: docs
weight: 370
url: /zh/net/aspose.email.storage.pst/personalstorage/savemessagetostream/
---
## PersonalStorage.SaveMessageToStream method

将邮件以 Outlook MSG 格式保存到流中，而无需将其加载到 `MapiMessage`。

```csharp
public void SaveMessageToStream(string entryId, Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | 字符串 | 消息的条目 ID。 |
| stream | Stream | 要写入的流。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *entryId* 为 `null` 或为空。 |
| ArgumentNullException | *stream* 为 `null`。 |

### 另请参见

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


