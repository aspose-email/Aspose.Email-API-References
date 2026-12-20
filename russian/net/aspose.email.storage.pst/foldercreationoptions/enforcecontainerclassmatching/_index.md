---
title: "FolderCreationOptions.EnforceContainerClassMatching"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство FolderCreationOptions. Получает или задает значение, указывающее, должен ли класс контейнера новой папки соответствовать классу контейнера её родительской папки."
type: docs
weight: 50
url: /ru/net/aspose.email.storage.pst/foldercreationoptions/enforcecontainerclassmatching/
---
## FolderCreationOptions.EnforceContainerClassMatching property

Получает или задаёт значение, указывающее, должен ли класс контейнера новой папки совпадать с классом контейнера её родительской папки.

```csharp
public bool EnforceContainerClassMatching { get; set; }
```

### Property Value

`true`, чтобы требовать совпадения классов контейнеров; иначе `false`. Значение по умолчанию — `false`.

## Замечания

Если `true`, попытка добавить папку, класс контейнера которой отличается от класса контейнера родительской папки, вызывает `InvalidOperationException`.

### См. также

* class [FolderCreationOptions](../)
* namespace [Aspose.Email.Storage.Pst](../../foldercreationoptions/)
* assembly [Aspose.Email](../../../)


