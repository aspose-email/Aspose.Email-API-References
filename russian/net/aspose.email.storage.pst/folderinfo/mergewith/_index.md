---
title: "FolderInfo.MergeWith"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод FolderInfo. Объединяет папку из другого PST с этой папкой."
type: docs
weight: 320
url: /ru/net/aspose.email.storage.pst/folderinfo/mergewith/
---
## MergeWith(FolderInfo) {#mergewith}

Объединяет папку из другого PST в эту папку.

```csharp
public void MergeWith(FolderInfo sourceFolder)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourceFolder | FolderInfo | Папка для объединения. Она должна принадлежать другому PST. |

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | *sourceFolder* принадлежит тому же PST. |
| NotImplementedException | PST находится в формате ANSI, который нельзя редактировать. |

### См. также

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## MergeWith(FolderInfo, bool) {#mergewith_1}

Объединяет папку из другого PST в эту папку и генерирует `ItemMoved` для объединённых сообщений и папок.

```csharp
public void MergeWith(FolderInfo sourceFolder, bool recursiveHandler)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourceFolder | FolderInfo | Папка для объединения. Она должна принадлежать другому PST. |
| recursiveHandler | Boolean | `true` чтобы вызвать `ItemMoved` для сообщений в подпапках *sourceFolder* тоже; `false` чтобы вызвать его только для сообщений непосредственно в *sourceFolder*. |

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | *sourceFolder* принадлежит тому же PST. |
| NotImplementedException | PST находится в формате ANSI, который нельзя редактировать. |

### См. также

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


