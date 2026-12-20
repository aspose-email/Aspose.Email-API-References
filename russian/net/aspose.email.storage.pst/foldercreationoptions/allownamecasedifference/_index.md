---
title: "FolderCreationOptions.AllowNameCaseDifference"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство FolderCreationOptions. Получает или задает значение, указывающее, разрешать ли различие в регистре имени при сравнении названий папок."
type: docs
weight: 20
url: /ru/net/aspose.email.storage.pst/foldercreationoptions/allownamecasedifference/
---
## FolderCreationOptions.AllowNameCaseDifference property

Получает или задаёт значение, указывающее, разрешать ли различие в регистре имён при сравнении названий папок.

```csharp
public bool AllowNameCaseDifference { get; set; }
```

### Property Value

`true`, если различие в регистре имени должно быть разрешено при сравнении названий папок; иначе `false`. Значение по умолчанию — `false`.

## Замечания

Если `true`, папка, название которой отличается от существующей только регистром, создаётся как отдельная папка. Если `false`, названия сравниваются без учёта регистра, и попытка добавить папку с названием, совпадающим с существующей, вызывает `InvalidOperationException`.

### См. также

* class [FolderCreationOptions](../)
* namespace [Aspose.Email.Storage.Pst](../../foldercreationoptions/)
* assembly [Aspose.Email](../../../)


