---
title: "PersonalStorage.GetParentFolder"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Возвращает папку, содержащую сообщение или папку"
type: docs
weight: 300
url: /ru/net/aspose.email.storage.pst/personalstorage/getparentfolder/
---
## GetParentFolder(string) {#getparentfolder_1}

Получает папку, содержащую сообщение или папку.

```csharp
public FolderInfo GetParentFolder(string entryIdString)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| entryIdString | String | Идентификатор записи сообщения или папки в виде строки. |

### Возвращаемое значение

Родительская папка.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *entryIdString* равно `null` или пустой. |

### См. также

* class [FolderInfo](../../folderinfo/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## GetParentFolder(byte[]) {#getparentfolder}

Получает папку, содержащую сообщение или папку.

```csharp
public FolderInfo GetParentFolder(byte[] entryId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | Byte[] | Идентификатор записи сообщения или папки. |

### Возвращаемое значение

Родительская папка.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *entryId* равен `null`. |
| InvalidOperationException | *entryId* идентифицирует корневую папку, у которой нет родителя. |

### См. также

* class [FolderInfo](../../folderinfo/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


