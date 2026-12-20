---
title: "PersonalStorage.ExtractMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。加载 MessageInfo 描述的完整消息"
type: docs
weight: 210
url: /zh/net/aspose.email.storage.pst/personalstorage/extractmessage/
---
## ExtractMessage(MessageInfo) {#extractmessage}

加载 [`MessageInfo`](../../messageinfo/) 描述的完整消息。

```csharp
public MapiMessage ExtractMessage(MessageInfo messageInfo)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageInfo | MessageInfo | 关于消息的信息，来自 `FolderInfo.GetContents` 或 `FolderInfo.EnumerateMessages`。 |

### 返回值

包含正文、收件人和附件的消息。

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageInfo* 未从 [`PersonalStorage`](../) 获取。 |

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [MessageInfo](../../messageinfo/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## ExtractMessage(byte[]) {#extractmessage_1}

加载具有指定条目 ID 的完整邮件。

```csharp
public MapiMessage ExtractMessage(byte[] entryId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | Byte[] | 消息的条目 ID。 |

### 返回值

包含正文、收件人和附件的消息。

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## ExtractMessage(string) {#extractmessage_2}

加载具有指定条目 ID 的完整邮件。

```csharp
public MapiMessage ExtractMessage(string entryId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | 字符串 | 消息的条目 ID，作为字符串。 |

### 返回值

包含正文、收件人和附件的消息。

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


