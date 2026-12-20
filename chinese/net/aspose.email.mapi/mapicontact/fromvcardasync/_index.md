---
title: "MapiContact.FromVCardAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiContact 方法。异步读取指定 vCard 文件中的 MapiContact。支持的 vCard 版本为 2.1 和 3.0"
type: docs
weight: 190
url: /zh/net/aspose.email.mapi/mapicontact/fromvcardasync/
---
## FromVCardAsync(string, CancellationToken) {#fromvcardasync_5}

异步读取指定 vCard 文件中的 [`MapiContact`](../)。支持的 vCard 版本为 2.1 和 3.0

```csharp
public static Task<MapiContact> FromVCardAsync(string filePath, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要读取的文件名 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

读取的 [`MapiContact`](../)

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或 `empty` |

### 另请参见

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## FromVCardAsync(string, VCardLoadOptions, CancellationToken) {#fromvcardasync_3}

异步读取指定 vCard 文件中的 [`MapiContact`](../)。支持的 vCard 版本为 2.1 和 3.0

```csharp
public static Task<MapiContact> FromVCardAsync(string filePath, VCardLoadOptions options, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要读取的文件名 |
| options | VCardLoadOptions | 加载 VCardContact 时的附加选项 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

读取的 [`MapiContact`](../)

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或 `empty` |

### 另请参见

* class [VCardLoadOptions](../../../aspose.email.personalinfo.vcard/vcardloadoptions/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## FromVCardAsync(Stream, CancellationToken) {#fromvcardasync_2}

异步读取包含 vCard 的指定流中的 [`MapiContact`](../)。支持的 vCard 版本为 2.1 和 3.0

```csharp
public static Task<MapiContact> FromVCardAsync(Stream stream, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要读取的流 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

读取的 [`MapiContact`](../)

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null` |
| NotSupportedException | *stream* 不支持读取 |

### 另请参见

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## FromVCardAsync(Stream, VCardLoadOptions, CancellationToken) {#fromvcardasync}

异步读取包含 vCard 的指定流中的 [`MapiContact`](../)。支持的 vCard 版本为 2.1 和 3.0

```csharp
public static Task<MapiContact> FromVCardAsync(Stream stream, VCardLoadOptions options, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要读取的流 |
| options | VCardLoadOptions | 加载 VCardContact 时的附加选项 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

读取的 [`MapiContact`](../)

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null` |
| NotSupportedException | *stream* 不支持读取 |

### 另请参见

* class [VCardLoadOptions](../../../aspose.email.personalinfo.vcard/vcardloadoptions/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)


