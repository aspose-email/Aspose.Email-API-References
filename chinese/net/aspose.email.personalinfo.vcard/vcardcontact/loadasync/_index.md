---
title: "VCardContact.LoadAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "VCardContact 方法。从包含 vCard 的指定流中读取 VCardContact。支持的 vCard 版本为 2.1 和 3.0。"
type: docs
weight: 190
url: /zh/net/aspose.email.personalinfo.vcard/vcardcontact/loadasync/
---
## LoadAsync(Stream, CancellationToken) {#loadasync_1}

从包含 VCard 的指定流读取一个 [`VCardContact`](../)。支持的 vCard 版本为 2.1 和 3.0。

```csharp
public static Task<VCardContact> LoadAsync(Stream stream, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要读取的流。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

从流中读取的联系人。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持读取。 |

### 另请参见

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(string, CancellationToken) {#loadasync_3}

从指定的 vCard 文件读取一个 [`VCardContact`](../)。支持的 vCard 版本为 2.1 和 3.0。

```csharp
public static Task<VCardContact> LoadAsync(string filePath, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要读取的 vCard 文件路径。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

从文件中读取的联系人。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |

### 另请参见

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(Stream, VCardLoadOptions, CancellationToken) {#loadasync}

从包含 VCard 的指定流读取一个 [`VCardContact`](../)。支持的 vCard 版本为 2.1 和 3.0。

```csharp
public static Task<VCardContact> LoadAsync(Stream stream, VCardLoadOptions options, 
    CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要读取的流。 |
| options | VCardLoadOptions | 控制读取联系人方式的选项。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

从流中读取的联系人。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持读取。 |

### 另请参见

* class [VCardLoadOptions](../../vcardloadoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(string, VCardLoadOptions, CancellationToken) {#loadasync_2}

从指定的 vCard 文件读取一个 [`VCardContact`](../)。支持的 vCard 版本为 2.1 和 3.0。

```csharp
public static Task<VCardContact> LoadAsync(string filePath, VCardLoadOptions options, 
    CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要读取的 vCard 文件路径。 |
| options | VCardLoadOptions | 控制读取联系人方式的选项。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

从文件中读取的联系人。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |

### 另请参见

* class [VCardLoadOptions](../../vcardloadoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)


