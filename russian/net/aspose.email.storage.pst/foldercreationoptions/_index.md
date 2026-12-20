---
title: "Класс FolderCreationOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Storage.Pst.FolderCreationOptions. Параметры создания подпапки с помощью FolderInfo.AddSubFolder: является ли имя путём, как сравниваются имена и класс контейнера новой папки."
type: docs
weight: 19230
url: /ru/net/aspose.email.storage.pst/foldercreationoptions/
---
## FolderCreationOptions class

Параметры создания подпапки с помощью `FolderInfo.AddSubFolder`: является ли имя путём, как сравниваются имена и класс‑контейнер новой папки.

```csharp
public class FolderCreationOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [FolderCreationOptions](foldercreationoptions/#constructor)() | Инициализирует новый экземпляр класса `FolderCreationOptions` с настройками по умолчанию: имя не является путём, имена сравниваются без учёта регистра, а класс контейнера — `IPF.Note`. |
| [FolderCreationOptions](foldercreationoptions/#constructor_1)(bool, bool) | Инициализирует новый экземпляр класса `FolderCreationOptions` с указанными параметрами. |
| [FolderCreationOptions](foldercreationoptions/#constructor_2)(bool, bool, string) | Инициализирует новый экземпляр класса `FolderCreationOptions` с указанными параметрами. |

## Свойства

| Имя | Описание |
| --- | --- |
| [AllowNameCaseDifference](../../aspose.email.storage.pst/foldercreationoptions/allownamecasedifference/) { get; set; } | Получает или задаёт значение, указывающее, разрешать ли различие в регистре имён при сравнении названий папок. |
| [ContainerClass](../../aspose.email.storage.pst/foldercreationoptions/containerclass/) { get; set; } | Получает или задаёт класс контейнера новой папки, определяющий тип содержащихся элементов, например `IPF.Note` для почты или `IPF.Appointment` для календаря. |
| [CreateHierarchy](../../aspose.email.storage.pst/foldercreationoptions/createhierarchy/) { get; set; } | Получает или задаёт значение, указывающее, создавать ли иерархию родительских папок. |
| [EnforceContainerClassMatching](../../aspose.email.storage.pst/foldercreationoptions/enforcecontainerclassmatching/) { get; set; } | Получает или задаёт значение, указывающее, должен ли класс контейнера новой папки совпадать с классом контейнера её родительской папки. |

### См. также

* namespace [Aspose.Email.Storage.Pst](../../aspose.email.storage.pst/)
* assembly [Aspose.Email](../../)


