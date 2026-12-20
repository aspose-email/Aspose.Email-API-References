---
title: "FolderInfo.MergeWithAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод FolderInfo. Асинхронно объединяет папку из другого PST с этой папкой"
type: docs
weight: 330
url: /ru/net/aspose.email.storage.pst/folderinfo/mergewithasync/
---
## MergeWithAsync(FolderInfo, CancellationToken) {#mergewithasync_1}

Асинхронно объединяет папку из другого PST в эту папку.

```csharp
public Task MergeWithAsync(FolderInfo sourceFolder, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourceFolder | FolderInfo | Папка для объединения. Она должна принадлежать другому PST. |
| token | CancellationToken | Токен для отмены операции. |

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

## MergeWithAsync(FolderInfo, bool, CancellationToken) {#mergewithasync}

Асинхронно объединяет папку из другого PST в эту папку и генерирует `ItemMoved` для объединённых сообщений и папок.

```csharp
public Task MergeWithAsync(FolderInfo sourceFolder, bool recursiveHandler, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourceFolder | FolderInfo | Папка для объединения. Она должна принадлежать другому PST. |
| token | Boolean | Токен для отмены операции. |
| recursiveHandler | CancellationToken | `true` чтобы вызвать `ItemMoved` для сообщений в подпапках *sourceFolder* тоже; `false` чтобы вызвать его только для сообщений непосредственно в *sourceFolder*. |

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | *sourceFolder* принадлежит тому же PST. |
| NotImplementedException | PST находится в формате ANSI, который нельзя редактировать. |

### См. также

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


