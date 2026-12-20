---
title: "MboxStorageWriter.WriteMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MboxStorageWriter 方法。将消息写入底层存储流"
type: docs
weight: 30
url: /zh/net/aspose.email.storage.mbox/mboxstoragewriter/writemessage/
---
## WriteMessage(MailMessage) {#writemessage}

将消息写入底层存储流。

```csharp
public abstract string WriteMessage(MailMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MailMessage | 要写入的消息。 |

### 返回值

已添加消息的字符串标识符。

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [MboxStorageWriter](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragewriter/)
* assembly [Aspose.Email](../../../)

---

## WriteMessage(MailMessage, out string) {#writemessage_1}

将消息写入底层存储流。

```csharp
public abstract string WriteMessage(MailMessage message, out string fromMarker)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MailMessage | 要写入的消息。 |
| fromMarker | String& | 在写入 MBox 存储文件时获取 From Marker。 |

### 返回值

已添加消息的字符串标识符。

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [MboxStorageWriter](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragewriter/)
* assembly [Aspose.Email](../../../)


