---
title: "FolderInfo.AddFile"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод FolderInfo. Добавляет файл в папку как новый элемент с указанным классом сообщения"
type: docs
weight: 130
url: /ru/net/aspose.email.storage.pst/folderinfo/addfile/
---
## FolderInfo.AddFile method

Добавляет файл в папку как новый элемент с указанным классом сообщения.

```csharp
public string AddFile(string fileName, string messageClass)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Путь к файлу, который нужно добавить. |
| messageClass | String | Класс сообщения нового элемента. |

### Возвращаемое значение

Идентификатор записи нового элемента.

### Исключения

| исключение | условие |
| --- | --- |
| NotImplementedException | PST находится в формате ANSI, который нельзя редактировать. |
| ArgumentNullException | *fileName* равно `null` или пусто. |
| InvalidOperationException | PST открыт только для чтения. |

### См. также

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


