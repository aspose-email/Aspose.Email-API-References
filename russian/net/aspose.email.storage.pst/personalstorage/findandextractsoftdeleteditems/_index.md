---
title: "PersonalStorage.FindAndExtractSoftDeletedItems"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Находит и извлекает все мягко удалённые сообщения из PST."
type: docs
weight: 250
url: /ru/net/aspose.email.storage.pst/personalstorage/findandextractsoftdeleteditems/
---
## PersonalStorage.FindAndExtractSoftDeletedItems method

Находит и извлекает все мягко удалённые сообщения PST.

```csharp
public IList<RestoredItemEntry> FindAndExtractSoftDeletedItems()
```

### Возвращаемое значение

Мягко удалённые сообщения, каждое с идентификатором записи папки, в которой оно находилось.

## Замечания

Мягко удалённые сообщения — это сообщения, которые были удалены, но их данные всё ещё находятся в PST. Для большого PST `FindAndEnumerateSoftDeletedItems` читает их по одному.

## Примеры

В этом примере восстанавливаются мягко удалённые сообщения и сохраняются как файлы .msg.

[C#]

```csharp
using (var pst = PersonalStorage.FromFile("archive.pst"))
{
    int count = 0;
    foreach (var entry in pst.FindAndExtractSoftDeletedItems())
    {
        // Папка, из которой было удалено сообщение, если она всё ещё существует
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

### См. также

* class [RestoredItemEntry](../../restoreditementry/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


