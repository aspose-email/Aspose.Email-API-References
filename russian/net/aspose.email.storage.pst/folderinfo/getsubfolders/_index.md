---
title: "FolderInfo.GetSubFolders"
second_title: "Aspose.Email для .NET справка по API"
description: "FolderInfo метод. Получает подпапки папки"
type: docs
weight: 310
url: /ru/net/aspose.email.storage.pst/folderinfo/getsubfolders/
---
## GetSubFolders() {#getsubfolders}

Получает подпапки папки.

```csharp
public FolderInfoCollection GetSubFolders()
```

### Возвращаемое значение

Подпапки.

## Замечания

Для папки с множеством подпапок `EnumerateFolders` читает их по одной.

### См. также

* class [FolderInfoCollection](../../folderinfocollection/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## GetSubFolders(FolderKind) {#getsubfolders_1}

Получает подпапки указанного типа.

```csharp
public FolderInfoCollection GetSubFolders(FolderKind kind)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| kind | FolderKind | Какие типы папок возвращать: обычные папки, папки поиска или оба типа. |

### Возвращаемое значение

Подпапки.

### См. также

* class [FolderInfoCollection](../../folderinfocollection/)
* enum [FolderKind](../../folderkind/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## GetSubFolders(MailQuery) {#getsubfolders_2}

Получает подпапки, соответствующие запросу.

```csharp
public FolderInfoCollection GetSubFolders(MailQuery query)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| query | MailQuery | Поисковый запрос, построенный с помощью [`PersonalStorageQueryBuilder`](../../personalstoragequerybuilder/), например с его полем `FolderName` или `ContentsCount`. |

### Возвращаемое значение

Подходящие подпапки.

### См. также

* class [FolderInfoCollection](../../folderinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


