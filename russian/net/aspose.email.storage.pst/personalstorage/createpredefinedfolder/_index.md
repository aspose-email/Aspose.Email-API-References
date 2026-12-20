---
title: "PersonalStorage.CreatePredefinedFolder"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Создаёт стандартную папку Outlook, такую как Входящие или Календарь, с указанным именем"
type: docs
weight: 160
url: /ru/net/aspose.email.storage.pst/personalstorage/createpredefinedfolder/
---
## CreatePredefinedFolder(string, StandardIpmFolder, bool) {#createpredefinedfolder_1}

Создаёт стандартную папку Outlook, например Входящие или Календарь, с указанным именем.

```csharp
public FolderInfo CreatePredefinedFolder(string name, StandardIpmFolder defaultFolder, 
    bool createHierarchy)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | String | Имя папки. |
| defaultFolder | StandardIpmFolder | Какую стандартную папку создать. |
| createHierarchy | Boolean | `true` чтобы рассматривать *name* как путь, разделённый обратными слешами, и создавать папки, которые ещё не существуют. |

### Возвращаемое значение

Новая папка.

### Исключения

| исключение | условие |
| --- | --- |
| NotImplementedException | PST находится в формате ANSI, который нельзя редактировать. |

### См. также

* class [FolderInfo](../../folderinfo/)
* enum [StandardIpmFolder](../../standardipmfolder/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## CreatePredefinedFolder(string, StandardIpmFolder) {#createpredefinedfolder}

Создаёт стандартную папку Outlook, например Входящие или Календарь, с указанным именем.

```csharp
public FolderInfo CreatePredefinedFolder(string name, StandardIpmFolder defaultFolder)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | String | Имя папки. |
| defaultFolder | StandardIpmFolder | Какую стандартную папку создать. |

### Возвращаемое значение

Новая папка.

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | PST открыт только для чтения. |
| NotImplementedException | PST находится в формате ANSI, который нельзя редактировать. |
| InvalidOperationException | Эта стандартная папка уже существует в PST. |
| NotImplementedException | Файл является OST. |

### См. также

* class [FolderInfo](../../folderinfo/)
* enum [StandardIpmFolder](../../standardipmfolder/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


