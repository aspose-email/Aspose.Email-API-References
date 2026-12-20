---
title: "PersonalStorage.FindAndExtractSoftDeletedItems"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。查找并提取 PST 中所有软删除的邮件。"
type: docs
weight: 250
url: /zh/net/aspose.email.storage.pst/personalstorage/findandextractsoftdeleteditems/
---
## PersonalStorage.FindAndExtractSoftDeletedItems method

查找并提取 PST 中所有软删除的邮件。

```csharp
public IList<RestoredItemEntry> FindAndExtractSoftDeletedItems()
```

### 返回值

软删除的邮件，每封邮件都带有其所在文件夹的条目 ID。

## 备注

软删除的邮件是指已被删除但其数据仍保留在 PST 中的邮件。对于大型 PST，`FindAndEnumerateSoftDeletedItems` 会一次读取一封。

## 示例

此示例恢复软删除的邮件并将其保存为 .msg 文件。

[C#]

```csharp
using (var pst = PersonalStorage.FromFile("archive.pst"))
{
    int count = 0;
    foreach (var entry in pst.FindAndExtractSoftDeletedItems())
    {
        // 邮件被删除的文件夹（如果仍然存在）
        string folderName = pst.TryToGetFolderById(entry.FolderId, out FolderInfo folder)
            ? folder.DisplayName
            : "(unknown folder)";

        Console.WriteLine($"{entry.Item.Subject} from {folderName}");
        entry.Item.Save($"recovered_{++count}.msg");
    }
}
```

[Visual Basic]

```csharp
Using pst As PersonalStorage = PersonalStorage.FromFile("archive.pst")
    Dim count As Integer = 0
    For Each entry As RestoredItemEntry In pst.FindAndExtractSoftDeletedItems()
        ' The folder the message was deleted from, if it still exists
        Dim folder As FolderInfo = Nothing
        Dim folderName As String = If(pst.TryToGetFolderById(entry.FolderId, folder),
            folder.DisplayName, "(unknown folder)")

        Console.WriteLine($"{entry.Item.Subject} from {folderName}")
        count += 1
        entry.Item.Save($"recovered_{count}.msg")
    Next
End Using
```

### 另请参见

* class [RestoredItemEntry](../../restoreditementry/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


