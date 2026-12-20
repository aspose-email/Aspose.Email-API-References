---
title: "MapiContact.SaveAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiContact 方法。异步将此 MapiContact 保存到使用默认选项的 vCard 文件。支持的 vCard 版本为 2.1"
type: docs
weight: 170
url: /zh/net/aspose.email.mapi/mapicontact/saveasync/
---
## SaveAsync(string, CancellationToken) {#saveasync_5}

异步将此 [`MapiContact`](../) 保存到使用默认选项的 vCard 文件。支持的 vCard 版本为 2.1

```csharp
public Task SaveAsync(string filePath, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | vCard 文件名 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或 `empty` |

### 另请参见

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(string, ContactSaveFormat, CancellationToken) {#saveasync_3}

异步将此 [`MapiContact`](../) 保存到使用默认选项的指定文件，格式为 vCard。支持的保存格式为 vCard。

```csharp
public Task SaveAsync(string filePath, ContactSaveFormat saveFormat, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | vCard 文件名 |
| saveFormat | ContactSaveFormat | 保存格式 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或 `empty` |
| NotSupportedException | 不支持指定的格式 |

### 另请参见

* enum [ContactSaveFormat](../../contactsaveformat/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(string, ContactSaveOptions, CancellationToken) {#saveasync_4}

异步将此 [`MapiContact`](../) 保存到文件，使用指定的保存选项。支持的保存选项为 [`VCardSaveOptions`](../../../aspose.email.personalinfo.vcard/vcardsaveoptions/)

```csharp
public Task SaveAsync(string filePath, ContactSaveOptions saveOptions, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | vCard 文件名 |
| saveOptions | ContactSaveOptions | 保存选项 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或 `empty` |
| ArgumentNullException | *saveOptions* 为 `null` |
| NotSupportedException | 某些保存选项不受支持 |

### 另请参见

* class [ContactSaveOptions](../../contactsaveoptions/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(Stream, ContactSaveFormat, CancellationToken) {#saveasync}

异步将此 [`MapiContact`](../) 保存到给定的流，使用 vCard 格式。支持的 vCard 版本为 2.1

```csharp
public Task SaveAsync(Stream stream, ContactSaveFormat saveFormat, 
    CancellationToken token = default)
```

| 参数 | 描述 |
| --- | --- |
| stream | 用于保存的流 |
| 令牌 | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null` |
| NotSupportedException | *stream* 不支持写入 |

### 另请参见

* enum [ContactSaveFormat](../../contactsaveformat/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(Stream, ContactSaveOptions, CancellationToken) {#saveasync_1}

异步地将此 [`MapiContact`](../) 保存到给定的流，使用指定的保存选项。支持的保存选项是 [`VCardSaveOptions`](../../../aspose.email.personalinfo.vcard/vcardsaveoptions/)

```csharp
public Task SaveAsync(Stream stream, ContactSaveOptions saveOptions, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 用于保存的流 |
| saveOptions | ContactSaveOptions | 保存选项 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 或 *saveOptions* 为 `null` |
| NotSupportedException | *stream* 不支持写入 |
| ArgumentException | *saveOptions* 不正确 |
| NotSupportedException | 某些保存选项不受支持 |

### 另请参见

* class [ContactSaveOptions](../../contactsaveoptions/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(Stream, CancellationToken) {#saveasync_2}

异步地将此 [`MapiContact`](../) 保存到给定的流。支持的保存格式是 vCard。

```csharp
public Task SaveAsync(Stream stream, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要保存到的流。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持写入。 |

### 另请参见

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)


