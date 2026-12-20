---
title: "Класс MapiCalendarSaveOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MapiCalendarSaveOptions. Базовый класс для параметров сохранения MapiCalendar. Производный класс выбирает формат"
type: docs
weight: 17020
url: /ru/net/aspose.email.mapi/mapicalendarsaveoptions/
---
## MapiCalendarSaveOptions class

Базовый класс для параметров сохранения [`MapiCalendar`](../mapicalendar/). Производный класс выбирает формат.

```csharp
public abstract class MapiCalendarSaveOptions
```

## Свойства

| Имя | Описание |
| --- | --- |
| [ProductId](../../aspose.email.mapi/mapicalendarsaveoptions/productid/) { get; set; } | Получает или задает идентификатор продукта, создавшего файл iCalendar, записываемый в его свойство `PRODID`. |
| [SaveFormat](../../aspose.email.mapi/mapicalendarsaveoptions/saveformat/) { get; } | Получает формат, в который сохраняются эти параметры. |
| static [DefaultIcs](../../aspose.email.mapi/mapicalendarsaveoptions/defaultics/) { get; } | Получает новые параметры сохранения iCalendar со значениями по умолчанию. |
| static [DefaultMsg](../../aspose.email.mapi/mapicalendarsaveoptions/defaultmsg/) { get; } | Получает новые параметры сохранения MSG со значениями по умолчанию. |

## Методы

| Имя | Описание |
| --- | --- |
| static [FromSaveFormat](../../aspose.email.mapi/mapicalendarsaveoptions/fromsaveformat/)(AppointmentSaveFormat) | Получает параметры сохранения по умолчанию для указанного формата. |

## Замечания

Используйте [`MapiCalendarIcsSaveOptions`](../mapicalendaricssaveoptions/) для iCalendar и [`MapiCalendarMsgSaveOptions`](../mapicalendarmsgsaveoptions/) для MSG, либо получите параметры по умолчанию с помощью [`DefaultIcs`](./defaultics/), [`DefaultMsg`](./defaultmsg/) или [`FromSaveFormat`](./fromsaveformat/).

### См. также

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


