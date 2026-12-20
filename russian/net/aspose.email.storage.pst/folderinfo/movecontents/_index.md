---
title: "FolderInfo.MoveContents"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод FolderInfo. Перемещает все сообщения этой папки в другую папку."
type: docs
weight: 340
url: /ru/net/aspose.email.storage.pst/folderinfo/movecontents/
---
## FolderInfo.MoveContents method

Перемещает все сообщения этой папки в другую папку.

```csharp
public void MoveContents(FolderInfo newFolder)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| newFolder | FolderInfo | Папка, в которую переместить сообщения. |

### Исключения

| исключение | условие |
| --- | --- |
| NotImplementedException | PST находится в формате ANSI, который нельзя редактировать. |
| ArgumentNullException | *newFolder* равно `null`. |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *newFolder* не был получен из [`PersonalStorage`](../../personalstorage/). |

### См. также

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


