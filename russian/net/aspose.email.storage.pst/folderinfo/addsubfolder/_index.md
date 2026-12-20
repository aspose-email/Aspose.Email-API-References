---
title: "FolderInfo.AddSubFolder"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод FolderInfo. Добавляет подпапку. При использовании createHierarchy имя может быть путём, и недостающие папки будут созданы"
type: docs
weight: 170
url: /ru/net/aspose.email.storage.pst/folderinfo/addsubfolder/
---
## AddSubFolder(string, bool) {#addsubfolder_2}

Добавляет подпапку. С помощью *createHierarchy* имя может быть путем, и отсутствующие папки создаются.

```csharp
public FolderInfo AddSubFolder(string name, bool createHierarchy)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | String | Имя подпапки или путь, например `Parent\Child`, когда *createHierarchy* равно `true`. |
| createHierarchy | Boolean | `true` чтобы рассматривать *name* как путь, разделённый обратными слешами, и создавать папки, которые ещё не существуют. |

### Возвращаемое значение

Новая подпапка.

### Исключения

| исключение | условие |
| --- | --- |
| NotImplementedException | PST находится в формате ANSI, который нельзя редактировать. |
| ArgumentNullException | *name* равно `null` или пусто. |
| InvalidOperationException | PST открыт только для чтения. |

## Замечания

Новая папка получает класс контейнера этой папки, или `IPF.Note`, если у этой папки его нет.

### См. также

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## AddSubFolder(string) {#addsubfolder}

Добавляет подпапку с указанным именем.

```csharp
public FolderInfo AddSubFolder(string name)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | String | Имя подпапки. |

### Возвращаемое значение

Новая подпапка.

### Исключения

| исключение | условие |
| --- | --- |
| NotImplementedException | PST находится в формате ANSI, который нельзя редактировать. |
| ArgumentNullException | *name* равно `null` или пусто. |
| InvalidOperationException | PST открыт только для чтения. |
| InvalidOperationException | Подпапка с таким именем уже существует. Имена сравниваются без учёта регистра. |

## Замечания

Новая папка получает класс контейнера этой папки, или `IPF.Note`, если у этой папки его нет.

### См. также

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## AddSubFolder(string, string) {#addsubfolder_3}

Добавляет подпапку с указанным именем и классом контейнера.

```csharp
public FolderInfo AddSubFolder(string name, string containerClass)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | String | Имя подпапки. |
| containerClass | String | Класс контейнера новой папки, например `IPF.Note` для почты или `IPF.Appointment` для календаря. |

### Возвращаемое значение

Новая подпапка.

### Исключения

| исключение | условие |
| --- | --- |
| NotImplementedException | PST находится в формате ANSI, который нельзя редактировать. |
| ArgumentNullException | *name* равно `null` или пусто. |
| InvalidOperationException | PST открыт только для чтения. |
| InvalidOperationException | Подпапка с таким именем уже существует. Имена сравниваются без учёта регистра. |

### См. также

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## AddSubFolder(string, FolderCreationOptions) {#addsubfolder_1}

Добавляет подпапку с указанным именем в текущую папку, используя предоставленные параметры создания.

```csharp
public FolderInfo AddSubFolder(string name, FolderCreationOptions creationOptions)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | String | Имя добавляемой подпапки. |
| creationOptions | FolderCreationOptions | Параметры создания подпапки. |

### Возвращаемое значение

Объект [`FolderInfo`](../), представляющий добавленную подпапку.

### Исключения

| исключение | условие |
| --- | --- |
| NotImplementedException | выбрасывает исключение, если версия PST‑файла ANSI. |
| ArgumentNullException | выбрасывает исключение, если имя подпапки равно null или пусто. |
| InvalidOperationException | выбрасывает исключение, если PST открыт только для чтения. |
| InvalidOperationException | выбрасывает исключение, если папка с таким же именем уже существует. Наличие одинаковых имён папок будет зависеть от параметра [`AllowNameCaseDifference`](../../foldercreationoptions/allownamecasedifference/). |

## Замечания

*name* can be a path with backslash separators, such as `Parent1\Parent2\Subfolder`; set `FolderCreationOptions.CreateHierarchy` to create the parent folders that do not exist yet. Whether a folder with the same name already exists depends on `FolderCreationOptions.AllowNameCaseDifference`: when it is `false` (the default), names are compared case-insensitively and an existing name throws `InvalidOperationException`; when it is `true`, a name that differs only in case creates a new folder.

## Примеры

В этом примере создаётся папка на три уровня глубже, добавляя отсутствующие родительские папки.

[C#]

```csharp
using (var pst = PersonalStorage.FromFile("archive.pst"))
{
    // Рассматривать имя как путь и создавать папки, которых ещё нет.
    var options = new FolderCreationOptions { CreateHierarchy = true };

    var folder = pst.RootFolder.AddSubFolder(@"Projects\2026\Reports", options);
    Console.WriteLine($"Created {folder.DisplayName}");
}
```

[Visual Basic]

```csharp
Using pst As PersonalStorage = PersonalStorage.FromFile("archive.pst")
    ' Treat the name as a path and create the folders that do not exist yet
    Dim options As New FolderCreationOptions With {.CreateHierarchy = True}

    Dim folder As FolderInfo = pst.RootFolder.AddSubFolder("Projects\2026\Reports", options)
    Console.WriteLine($"Created {folder.DisplayName}")
End Using
```

### См. также

* class [FolderCreationOptions](../../foldercreationoptions/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


