---
title: "MapiContact.Load"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiContact 方法。从指定文件加载 MapiContact"
type: docs
weight: 30
url: /zh/net/aspose.email.mapi/mapicontact/load/
---
## Load(string) {#load_1}

从指定文件加载一个 [`MapiContact`](../)。

```csharp
public static MapiContact Load(string filePath)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要加载的文件路径。 |

### 返回值

返回一个已从指定文件加载的 [`MapiContact`](../) 实例。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或 `empty`。 |
| FileNotFoundException | 指定的文件不存在。 |
| InvalidOperationException | 该文件既不包含联系人项，也不包含 vCard。 |

## 备注

接受 [`Save`](../save/) 可以生成的两种格式：一个包含联系人项的 Outlook MSG 文件，以及一个 vCard 文件（如 [`FromVCard`](../fromvcard/) 读取时那样）。这使得 `MapiContact.Load(path)` 成为 `contact.Save(path)` 的逆操作，后者默认写入 vCard。

### 另请参见

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream) {#load}

从指定流加载一个 [`MapiContact`](../)。

```csharp
public static MapiContact Load(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要加载的流。 |

### 返回值

返回一个已从指定流加载的 [`MapiContact`](../) 实例。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持读取。 |
| InvalidOperationException | 该流既不包含联系人项，也不包含 vCard。 |

## 备注

接受 [`Save`](../save/) 可以生成的两种格式：一个包含联系人项的 Outlook MSG 文件，以及一个 vCard 文件（如 [`FromVCard`](../fromvcard/) 读取时那样）。这使得 `MapiContact.Load(path)` 成为 `contact.Save(path)` 的逆操作，后者默认写入 vCard。

无论当前指针位置如何，流都会从其开头读取。

### 另请参见

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)


