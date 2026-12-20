---
title: "MapiAttachmentCollection.Add"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiAttachmentCollection 方法。将消息作为嵌入式消息附加。"
type: docs
weight: 20
url: /zh/net/aspose.email.mapi/mapiattachmentcollection/add/
---
## Add(string, MapiMessage) {#add}

将消息作为嵌入式消息附加。

```csharp
public MapiAttachment Add(string name, MapiMessage msg)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | 字符串 | 附件的名称。 |
| msg | MapiMessage | 要附加的消息。 |

### 返回值

新的 [`MapiAttachment`](../../mapiattachment/)。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *msg* 为 `null`。 |

### 另请参见

* class [MapiAttachment](../../mapiattachment/)
* class [MapiMessage](../../mapimessage/)
* class [MapiAttachmentCollection](../)
* namespace [Aspose.Email.Mapi](../../mapiattachmentcollection/)
* assembly [Aspose.Email](../../../)

---

## Add(string, byte[]) {#add_2}

添加一个内容位于内存中的文件附件。

```csharp
public MapiAttachment Add(string name, byte[] data)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | 字符串 | 附件的文件名。 |
| 数据 | Byte[] | 文件的内容。 |

### 返回值

新的 [`MapiAttachment`](../../mapiattachment/)。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *name* 为 `null` 或为空。 |
| ArgumentNullException | *data* 为 `null`。 |

### 另请参见

* class [MapiAttachment](../../mapiattachment/)
* class [MapiAttachmentCollection](../)
* namespace [Aspose.Email.Mapi](../../mapiattachmentcollection/)
* assembly [Aspose.Email](../../../)

---

## Add(string, Stream) {#add_3}

添加一个内容从流读取的新附件。

```csharp
public MapiAttachment Add(string name, Stream content)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | 字符串 | 附件的文件名。 |
| content | Stream | 附件内容。流必须是可定位且可读取的。内容取自流的当前位置到末尾，范围在本次调用时固定。流必须保持打开状态，直至消息保存或访问附件内容，且调用方保留其所有权。 |

### 返回值

新的 [`MapiAttachment`](../../mapiattachment/)。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果名称为 null 或为空，或内容为 null，则抛出异常。 |
| ArgumentException | 如果内容流不可定位或不可读取，则抛出异常。 |

## 备注

内容不会复制到内存中：在保存消息或访问附件内容时按需从流中读取。如果在本次调用与读取附件之间修改流的内容，结果未定义。

不同于 [`Attachment`](../../../aspose.email/attachment/)，后者一次性将 MIME 内容读取到自身存储中，因此能够容忍仅向前的流，而此方法要求流可定位：内容在每次保存时都会重新读取，并且必须预先知道其长度。

### 另请参见

* class [MapiAttachment](../../mapiattachment/)
* class [MapiAttachmentCollection](../)
* namespace [Aspose.Email.Mapi](../../mapiattachmentcollection/)
* assembly [Aspose.Email](../../../)

---

## Add(string, Stream, bool) {#add_4}

添加一个内容从流读取的新附件。

```csharp
public MapiAttachment Add(string name, Stream content, bool leaveStreamOpen)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | 字符串 | 附件的文件名。 |
| content | Stream | 附件内容。流必须是可定位且可读取的。内容取自流的当前位置到末尾，范围在本次调用时固定。流必须保持打开状态，直至消息保存或访问附件内容。 |
| leaveStreamOpen | 布尔 | 当 `false` 时，流随所属消息一起释放，因此必须释放消息。 当 `true` 时，调用方保留流的所有权。 |

### 返回值

新的 [`MapiAttachment`](../../mapiattachment/)。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果名称为 null 或为空，或内容为 null，则抛出异常。 |
| ArgumentException | 如果内容流不可定位或不可读取，则抛出异常。 |

### 另请参见

* class [MapiAttachment](../../mapiattachment/)
* class [MapiAttachmentCollection](../)
* namespace [Aspose.Email.Mapi](../../mapiattachmentcollection/)
* assembly [Aspose.Email](../../../)

---

## Add(string, ReferenceAttachmentOptions) {#add_1}

使用指定的名称和配置选项向集合添加引用附件。

```csharp
public MapiAttachment Add(string name, ReferenceAttachmentOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | 字符串 | 在消息中显示的附件名称。 |
| options | ReferenceAttachmentOptions | 一个 [`ReferenceAttachmentOptions`](../../referenceattachmentoptions/) 实例，包含参考附件的配置细节，例如共享链接、URL 和提供者名称。 |

### 返回值

新的 [`MapiAttachment`](../../mapiattachment/)。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *options* 为 `null`，则抛出异常。 |

## 备注

此方法向消息添加参考附件，并根据提供的 [`ReferenceAttachmentOptions`](../../referenceattachmentoptions/) 对象应用额外属性。额外属性包括权限类型、原始权限类型、文件夹指示器、提供者端点 URL、预览 URL 和缩略图 URL。

## 示例

以下示例演示如何在 C# 中使用此方法：

[C#]

```csharp
var options = new ReferenceAttachmentOptions(
    "https://drive.google.com/file/d/1HJ-M3F2qq1oRrTZ2GZhUdErJNy2CT3DF/",
    "https://drive.google.com/drive/my-drive",
    "GoogleDrive"
)
{
    PermissionType = AttachmentPermissionType.AnyoneCanEdit,
    OriginalPermissionType = 0,
    IsFolder = false
};

msg.Attachments.Add("Document.pdf", options);
```

以下示例演示如何在 Visual Basic 中使用此方法：

[Visual Basic]

```csharp
Dim options As New ReferenceAttachmentOptions(
    "https://drive.google.com/file/d/1HJ-M3F2qq1oRrTZ2GZhUdErJNy2CT3DF/",
    "https://drive.google.com/drive/my-drive",
    "GoogleDrive"
)
options.PermissionType = AttachmentPermissionType.AnyoneCanEdit
options.OriginalPermissionType = 0
options.IsFolder = False

msg.Attachments.Add("Document.pdf", options)
```

### 另请参见

* class [MapiAttachment](../../mapiattachment/)
* class [ReferenceAttachmentOptions](../../referenceattachmentoptions/)
* class [MapiAttachmentCollection](../)
* namespace [Aspose.Email.Mapi](../../mapiattachmentcollection/)
* assembly [Aspose.Email](../../../)

---

## Add(MapiAttachment) {#add_5}

将现有附件添加到集合的末尾。

```csharp
public void Add(MapiAttachment item)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 项目 | MapiAttachment | 要添加的附件。 |

### 另请参见

* class [MapiAttachment](../../mapiattachment/)
* class [MapiAttachmentCollection](../)
* namespace [Aspose.Email.Mapi](../../mapiattachmentcollection/)
* assembly [Aspose.Email](../../../)


