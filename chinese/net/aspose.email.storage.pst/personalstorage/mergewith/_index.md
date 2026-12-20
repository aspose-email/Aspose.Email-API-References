---
title: "PersonalStorage.MergeWith"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。将一个或多个其他 PST 文件合并到此 PST 中。"
type: docs
weight: 330
url: /zh/net/aspose.email.storage.pst/personalstorage/mergewith/
---
## MergeWith(string[]) {#mergewith_1}

将一个或多个其他 PST 文件合并到此 PST 中。

```csharp
public void MergeWith(string[] sourceFileNames)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sourceFileNames | String[] | 要合并的 PST 文件的路径。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *sourceFileNames* 为 `null`。 |
| ArgumentException | *sourceFileNames* 的一个元素为 `null` 或为空。 |

## 备注

`StorageProcessing` 在每个源合并之前触发，`StorageProcessed` 在之后触发。

## 示例

此示例将两个 PST 文件合并到第三个文件中，并在每个文件合并时进行报告。

[C#]

```csharp
using (var pst = PersonalStorage.FromFile("merged.pst"))
{
    pst.StorageProcessing += (sender, e) => Console.WriteLine($"Merging {e.FileName}");

    // 将其他文件的内容添加到 merged.pst 中。
    pst.MergeWith(new[] { "2024.pst", "2025.pst" });
}
```

[Visual Basic]

```csharp
Using pst As PersonalStorage = PersonalStorage.FromFile("merged.pst")
    AddHandler pst.StorageProcessing, Sub(sender, e) Console.WriteLine($"Merging {e.FileName}")

    ' Add the contents of the other files to merged.pst
    pst.MergeWith(New String() {"2024.pst", "2025.pst"})
End Using
```

### 另请参见

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## MergeWith(Stream[]) {#mergewith}

将一个或多个其他 PST 流合并到此 PST 中。

```csharp
public void MergeWith(Stream[] sourceStreams)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sourceStreams | Stream[] | 要合并的 PST 数据流。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *sourceStreams* 为 `null`。 |
| ArgumentException | *sourceStreams* 的一个元素为 `null`。 |

## 备注

`StorageProcessing` 在每个源合并之前触发，`StorageProcessed` 在之后触发。

### 另请参见

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


