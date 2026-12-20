---
title: "Класс CalendarReader"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Calendar.CalendarReader. Читает события iCalendar файла или потока по одному."
type: docs
weight: 570
url: /ru/net/aspose.email.calendar/calendarreader/
---
## CalendarReader class

Читает события iCalendar (ICS) файла или потока одно за другим.

```csharp
public class CalendarReader
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [CalendarReader](calendarreader/#constructor)(Stream) | Инициализирует новый экземпляр класса `CalendarReader`, который читает указанный поток с параметрами по умолчанию. |
| [CalendarReader](calendarreader/#constructor_2)(string) | Инициализирует новый экземпляр класса `CalendarReader`, который читает указанный файл с параметрами по умолчанию. |
| [CalendarReader](calendarreader/#constructor_1)(Stream, AppointmentLoadOptions) | Инициализирует новый экземпляр класса `CalendarReader`, который читает указанный поток с заданными параметрами. |
| [CalendarReader](calendarreader/#constructor_3)(string, AppointmentLoadOptions) | Инициализирует новый экземпляр класса `CalendarReader`, который читает указанный файл с заданными параметрами. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Count](../../aspose.email.calendar/calendarreader/count/) { get; } | Возвращает количество событий (компоненты VEVENT) в календаре. |
| [Current](../../aspose.email.calendar/calendarreader/current/) { get; } | Возвращает событие, считанное последним вызовом `NextEvent`, или `null` до первого вызова. |
| [IsMultiEvents](../../aspose.email.calendar/calendarreader/ismultievents/) { get; } | Возвращает значение, указывающее, содержит ли календарь более одного события. |
| [Method](../../aspose.email.calendar/calendarreader/method/) { get; } | Возвращает iCalendar METHOD календаря. |
| [Version](../../aspose.email.calendar/calendarreader/version/) { get; } | Возвращает версию календаря: 2.0 для iCalendar, 1.0 для vCalendar. |

## Методы

| Имя | Описание |
| --- | --- |
| [LoadAsMultiple](../../aspose.email.calendar/calendarreader/loadasmultiple/)() | Читает все события календаря. |
| [NextEvent](../../aspose.email.calendar/calendarreader/nextevent/)() | Читает следующее событие и делает его доступным в `Current`. |

## Замечания

Используйте этот класс для календарей, содержащих более одного события, где [`Load`](../appointment/load/) вернёт только одну встречу.

Календарь разбирается при создании считывателя. Вызывайте [`NextEvent`](./nextevent/) до тех пор, пока он не вернёт `false`, и получайте каждое событие из [`Current`](./current/), либо вызовите [`LoadAsMultiple`](./loadasmultiple/), чтобы получить все события сразу. Читаются только события (компоненты VEVENT); задачи и компоненты свободного/занятого времени игнорируются.

Считыватель не держит открытый дескриптор источника: файл читается и закрывается внутри конструктора, поэтому после этого нечего освобождать.

## Примеры

Этот пример демонстрирует, как прочитать несколько событий из файла ICS и сохранить их в список объектов [`Appointment`](../appointment/).

[C#]

```csharp
// Создайте список для хранения встреч
var appointments = new List<Appointment>();

// Инициализируйте CalendarReader с путем к файлу ICS
var reader = new CalendarReader("US-Holidays.ics");

// Итерируйте события в файле ICS
while (reader.NextEvent())
{
    // Добавьте текущее событие в список встреч
    appointments.Add(reader.Current);
}

// Работа с встречами...
```

[Visual Basic]

```csharp
' Create a list to hold the appointments
Dim appointments As New List(Of Appointment)

' Initialize CalendarReader with the ICS file path
Dim reader As New CalendarReader("US-Holidays.ics")

' Iterate through the events in the ICS file
While reader.NextEvent()
    ' Add the current event to the appointments list
    appointments.Add(reader.Current)
End While

' Working with the appointments...
```

### См. также

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


