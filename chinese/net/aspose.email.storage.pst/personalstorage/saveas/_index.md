---
title: "PersonalStorage.SaveAs"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。将存储以指定格式保存到另一个文件"
type: docs
weight: 360
url: /zh/net/aspose.email.storage.pst/personalstorage/saveas/
---
## SaveAs(string, FileFormat) {#saveas_1}

将存储以指定格式保存到另一个文件中。

```csharp
public void SaveAs(string fileName, FileFormat format)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 要创建的文件路径。 |
| 格式 | FileFormat | 保存时使用的格式。 |

## 备注

用于快速的 OST 到 PST 转换。它不支持 Outlook 2013 及更高版本的 OST 文件；若要转换此类文件，请创建一个新的 PST 并调用其 [`MergeWith`](../mergewith/) 方法。

## 示例

此示例将 OST 文件转换为 PST。

[C#]

```csharp
using (var ost = PersonalStorage.FromFile("mailbox.ost"))
{
    ost.SaveAs("mailbox.pst", FileFormat.Pst);
}
```

[Visual Basic]

```csharp
Using ost As PersonalStorage = PersonalStorage.FromFile("mailbox.ost")
    ost.SaveAs("mailbox.pst", FileFormat.Pst)
End Using
```

### 另请参见

* enum [FileFormat](../../fileformat/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## SaveAs(Stream, FileFormat) {#saveas}

将存储以指定格式保存到流中。

```csharp
public void SaveAs(Stream stream, FileFormat format)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要写入的流。 |
| 格式 | FileFormat | 保存时使用的格式。 |

## 备注

用于快速的 OST 到 PST 转换。它不支持 Outlook 2013 及更高版本的 OST 文件；若要转换此类文件，请创建一个新的 PST 并调用其 [`MergeWith`](../mergewith/) 方法。

### 另请参见

* enum [FileFormat](../../fileformat/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


