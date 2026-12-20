---
title: "PersonalStorage.SplitInto"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。根据搜索条件将 PST 拆分为多个文件"
type: docs
weight: 380
url: /zh/net/aspose.email.storage.pst/personalstorage/splitinto/
---
## SplitInto(IList&lt;MailQuery&gt;, string) {#splitinto_2}

根据搜索条件将 PST 拆分为多个文件。

```csharp
public void SplitInto(IList<MailQuery> criteria, string path)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| criteria | IList`1 | 搜索条件。针对每个匹配的 [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 创建一个单独的 PST。 |
| path | 字符串 | 用于创建 PST 文件的文件夹。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *path* 为 `null` 或为空。 |

### 另请参见

* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## SplitInto(long, string, string) {#splitinto_1}

将 PST 拆分为约指定大小的文件，文件名前缀命名。

```csharp
public void SplitInto(long chunkSize, string partFileNamePrefix, string path)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| chunkSize | Int64 | 每个 PST 文件的大致大小（以字节为单位）。必须大于 271,360 字节。 |
| path | 字符串 | 用于创建 PST 文件的文件夹。 |
| partFileNamePrefix | 字符串 | 文件名的前缀。如果为 `null` 或为空，文件将没有前缀。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *path* 为 `null` 或为空。 |
| ArgumentException | *chunkSize* 不大于 271,360 字节，这是 PST 文件的最小大小。 |
| InvalidOperationException | 库在评估模式下运行，并且 *chunkSize* 大于 100,000,000 字节。 |

## 备注

文件名遵循模板 `{prefix}_part{number}.pst`；如果没有前缀，则省略 `{prefix}` 部分。每创建一个文件后，`StorageProcessed` 事件被触发。

## 示例

此示例将 PST 拆分为约 50 MB 的文件，并报告每个新文件。

[C#]

```csharp
using (var pst = PersonalStorage.FromFile("archive.pst"))
{
    pst.StorageProcessed += (sender, e) => Console.WriteLine($"Created {e.FileName}");

    // 约 50 MB 的文件，命名为 archive_part{number}.pst
    pst.SplitInto(50 * 1024 * 1024, "archive", @"C:\Split");
}
```

[Visual Basic]

```csharp
Using pst As PersonalStorage = PersonalStorage.FromFile("archive.pst")
    AddHandler pst.StorageProcessed, Sub(sender, e) Console.WriteLine($"Created {e.FileName}")

    ' Files of about 50 MB, named archive_part{number}.pst
    pst.SplitInto(50 * 1024 * 1024, "archive", "C:\Split")
End Using
```

### 另请参见

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## SplitInto(IList&lt;MailQuery&gt;, string, string) {#splitinto_3}

根据搜索条件将 PST 拆分为多个文件，文件名前缀命名。

```csharp
public void SplitInto(IList<MailQuery> criteria, string partFileNamePrefix, string path)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| criteria | IList`1 | 搜索条件。针对每个匹配的 [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 创建一个单独的 PST。 |
| path | 字符串 | 用于创建 PST 文件的文件夹。 |
| partFileNamePrefix | 字符串 | 文件名的前缀。如果为 `null` 或为空，文件将没有前缀。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *path* 为 `null` 或为空。 |

## 备注

文件名遵循模板 `{prefix}_part{number}.pst`；如果没有前缀，则省略 `{prefix}` 部分。每创建一个文件后，`StorageProcessed` 事件被触发。

### 另请参见

* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## SplitInto(long, string) {#splitinto}

将 PST 拆分为约指定大小的文件。

```csharp
public void SplitInto(long chunkSize, string path)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| chunkSize | Int64 | 每个 PST 文件的大致大小（以字节为单位）。必须大于 271,360 字节。 |
| path | 字符串 | 用于创建 PST 文件的文件夹。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *path* 为 `null` 或为空。 |
| ArgumentException | *chunkSize* 不大于 271,360 字节，这是 PST 文件的最小大小。 |
| InvalidOperationException | 库在评估模式下运行，并且 *chunkSize* 大于 100,000,000 字节。 |

### 另请参见

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


