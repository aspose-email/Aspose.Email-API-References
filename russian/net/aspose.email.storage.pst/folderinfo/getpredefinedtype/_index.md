---
title: "FolderInfo.GetPredefinedType"
second_title: "Aspose.Email для .NET справка по API"
description: "FolderInfo метод. Получает, какой стандартный Outlook‑папка (например, Входящие или Отправленные) соответствует этой папке."
type: docs
weight: 290
url: /ru/net/aspose.email.storage.pst/folderinfo/getpredefinedtype/
---
## FolderInfo.GetPredefinedType method

Определяет, какой стандартный папка Outlook, например Входящие или Отправленные, соответствует этой папке.

```csharp
public StandardIpmFolder GetPredefinedType(bool getForTopLevelParent)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| getForTopLevelParent | Boolean | `true` — проверять верхний уровень папки, к которой принадлежит данная папка, что указывает, находится ли она внутри стандартной папки; `false` — проверять саму эту папку. |

### Возвращаемое значение

Значение [`StandardIpmFolder`](../../standardipmfolder/), или `StandardIpmFolder.Unspecified`, если папка не является стандартной.

## Замечания

Используйте его, чтобы определить, является ли папка, или находится внутри, одной из стандартных папок Outlook.

### См. также

* enum [StandardIpmFolder](../../standardipmfolder/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


