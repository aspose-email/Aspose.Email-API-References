---
title: "PersonalStorage.AddAttachmentToMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。使用提供的流作为附件内容向指定的邮件添加附件"
type: docs
weight: 130
url: /zh/net/aspose.email.storage.pst/personalstorage/addattachmenttomessage/
---
## AddAttachmentToMessage(MessageInfo, string, Stream) {#addattachmenttomessage_1}

使用提供的流作为附件内容向指定消息添加附件。

```csharp
public void AddAttachmentToMessage(MessageInfo messageInfo, string name, Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageInfo | MessageInfo | 表示目标邮件的 [`MessageInfo`](../../messageinfo/) 对象。 |
| 名称 | 字符串 | 要添加的附件的名称。 |
| stream | Stream | 包含附件数据的流。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *messageInfo*、*name* 或 *stream* 为 `null` 或为空，则抛出。 |

## 备注

此方法不会关闭或释放提供的 *stream*。

### 另请参见

* class [MessageInfo](../../messageinfo/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## AddAttachmentToMessage(MessageInfo, string) {#addattachmenttomessage}

使用提供路径下的文件向指定消息添加附件。

```csharp
public void AddAttachmentToMessage(MessageInfo messageInfo, string filePath)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageInfo | MessageInfo | 表示目标邮件的 [`MessageInfo`](../../messageinfo/) 对象。 |
| filePath | 字符串 | 要作为附件添加的文件的完整路径。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *messageInfo* 或 *filePath* 为 `null` 或为空，则抛出。 |
| FileNotFoundException | 如果 *filePath* 指定的文件不存在，则抛出。 |

### 另请参见

* class [MessageInfo](../../messageinfo/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## AddAttachmentToMessage(string, string, Stream) {#addattachmenttomessage_3}

使用提供的流向由指定条目 ID 标识的邮件添加附件。

```csharp
public void AddAttachmentToMessage(string entryId, string name, Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | 字符串 | 目标邮件的条目 ID。 |
| 名称 | 字符串 | 要添加的附件的名称。 |
| stream | Stream | 包含附件数据的流。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *entryId*、*name* 或 *stream* 为 `null` 或为空，则抛出。 |

## 备注

此方法不会关闭或释放提供的 *stream*。

### 另请参见

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## AddAttachmentToMessage(string, string) {#addattachmenttomessage_2}

使用提供路径下的文件向由指定条目 ID 标识的消息添加附件。

```csharp
public void AddAttachmentToMessage(string entryId, string filePath)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | 字符串 | 目标邮件的条目 ID。 |
| filePath | 字符串 | 要作为附件添加的文件的完整路径。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *entryId* 或 *filePath* 为 `null` 或为空，则抛出。 |
| FileNotFoundException | 如果 *filePath* 指定的文件不存在，则抛出。 |

### 另请参见

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


