---
title: "Класс MapiDistributionListSaveOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MapiDistributionListSaveOptions. Параметры для сохранения списка рассылки"
type: docs
weight: 17350
url: /ru/net/aspose.email.mapi/mapidistributionlistsaveoptions/
---
## MapiDistributionListSaveOptions class

Параметры сохранения списка рассылки.

```csharp
public sealed class MapiDistributionListSaveOptions : ContactSaveOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiDistributionListSaveOptions](mapidistributionlistsaveoptions/)(ContactSaveFormat) | Инициализирует новый экземпляр класса `MapiDistributionListSaveOptions`, который сохраняет в указанный формат. |

## Свойства

| Имя | Описание |
| --- | --- |
| static [Default](../../aspose.email.mapi/mapidistributionlistsaveoptions/default/) { get; } | Получает новые параметры, сохраняющие в формат MSG. |
| [ProductId](../../aspose.email.mapi/contactsaveoptions/productid/) { get; set; } | Получает или задает идентификатор продукта, создавшего vCard, записываемый в его свойство `PRODID`. |
| [SaveFormat](../../aspose.email.mapi/contactsaveoptions/saveformat/) { get; } | Получает формат, в который сохраняет этот объект параметров. |
| [Version](../../aspose.email.mapi/contactsaveoptions/version/) { get; set; } | Получает или задает версию vCard для записи. Используется только при сохранении контакта в vCard. |

## Замечания

Формат задаётся в конструкторе: MSG или vCard. WebDAV не поддерживается для списков рассылки.

### См. также

* class [ContactSaveOptions](../contactsaveoptions/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


