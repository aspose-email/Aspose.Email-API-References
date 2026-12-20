---
title: "PersonalStorage.MoveItem"
second_title: "Aspose.Email для .NET справка по API"
description: "PersonalStorage method. Перемещает сообщение в другую папку того же PST"
type: docs
weight: 350
url: /ru/net/aspose.email.storage.pst/personalstorage/moveitem/
---
## MoveItem(MessageInfo, FolderInfo) {#moveitem_1}

Перемещает сообщение в другую папку того же PST.

```csharp
public void MoveItem(MessageInfo message, FolderInfo newFolder)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MessageInfo | Сообщение для перемещения. |
| newFolder | FolderInfo | Папка, в которую переместить сообщение. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *message* равно `null`. |
| ArgumentNullException | *newFolder* равно `null`. |
| NotImplementedException | PST находится в формате ANSI, который нельзя редактировать. |

### См. также

* class [MessageInfo](../../messageinfo/)
* class [FolderInfo](../../folderinfo/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## MoveItem(FolderInfo, FolderInfo) {#moveitem}

Перемещает папку в другую родительскую папку того же PST.

```csharp
public void MoveItem(FolderInfo folder, FolderInfo newFolder)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | FolderInfo | Папка для перемещения. |
| newFolder | FolderInfo | Новая родительская папка. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *folder* равно `null`. |
| ArgumentNullException | *newFolder* равно `null`. |
| NotImplementedException | PST находится в формате ANSI, который нельзя редактировать. |
| InvalidOperationException | *folder* является корневой папкой, которую нельзя переместить. |
| InvalidOperationException | *newFolder* — это *folder*. |
| InvalidOperationException | *newFolder* является подпапкой *folder*. |

### См. также

* class [FolderInfo](../../folderinfo/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


