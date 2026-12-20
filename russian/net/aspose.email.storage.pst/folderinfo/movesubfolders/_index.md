---
title: "FolderInfo.MoveSubfolders"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод FolderInfo. Перемещает все подпапки этой папки в другую родительскую папку"
type: docs
weight: 350
url: /ru/net/aspose.email.storage.pst/folderinfo/movesubfolders/
---
## FolderInfo.MoveSubfolders method

Перемещает все подпапки этой папки в другую родительскую папку.

```csharp
public void MoveSubfolders(FolderInfo newFolder)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| newFolder | FolderInfo | Новая родительская папка. |

### Исключения

| исключение | условие |
| --- | --- |
| NotImplementedException | PST находится в формате ANSI, который нельзя редактировать. |
| ArgumentNullException | *newFolder* равно `null`. |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *newFolder* не был получен из [`PersonalStorage`](../../personalstorage/). |
| InvalidOperationException | *newFolder* является подпапкой этой папки. |

### См. также

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


