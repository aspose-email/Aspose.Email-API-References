---
title: "Класс MapiCalendarIcsSaveOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MapiCalendarIcsSaveOptions. Параметры для сохранения MapiCalendar в формат iCalendar .ics"
type: docs
weight: 16910
url: /ru/net/aspose.email.mapi/mapicalendaricssaveoptions/
---
## MapiCalendarIcsSaveOptions class

Параметры для сохранения [`MapiCalendar`](../mapicalendar/) в формат iCalendar (.ics).

```csharp
public class MapiCalendarIcsSaveOptions : MapiCalendarSaveOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiCalendarIcsSaveOptions](mapicalendaricssaveoptions/)() | Инициализирует новый экземпляр класса `MapiCalendarIcsSaveOptions`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [KeepOriginalDateTimeStamp](../../aspose.email.mapi/mapicalendaricssaveoptions/keeporiginaldatetimestamp/) { get; set; } | Получает или задает значение, указывающее, будет ли оригинальная метка даты и времени (`DTSTAMP`) элемента записана вместо времени сохранения. |
| [ProductId](../../aspose.email.mapi/mapicalendarsaveoptions/productid/) { get; set; } | Получает или задает идентификатор продукта, создавшего файл iCalendar, записываемый в его свойство `PRODID`. |
| [SaveFormat](../../aspose.email.mapi/mapicalendarsaveoptions/saveformat/) { get; } | Получает формат, в который сохраняются эти параметры. |

## Замечания

Передайте экземпляр в [`Save`](../mapicalendar/save/). [`KeepOriginalDateTimeStamp`](./keeporiginaldatetimestamp/) сохраняет `DTSTAMP` элемента, а унаследованный [`ProductId`](../mapicalendarsaveoptions/productid/) задает `PRODID` файла.

### См. также

* class [MapiCalendarSaveOptions](../mapicalendarsaveoptions/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


