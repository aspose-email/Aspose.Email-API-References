---
title: "Класс CalendarWriter"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Calendar.CalendarWriter. Записывает события в файл iCalendar ICS или поток последовательно"
type: docs
weight: 580
url: /ru/net/aspose.email.calendar/calendarwriter/
---
## CalendarWriter class

Записывает события в iCalendar (ICS) файл или поток, одно за другим.

```csharp
public class CalendarWriter : IDisposable
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [CalendarWriter](calendarwriter/#constructor)(Stream) | Инициализирует новый экземпляр класса `CalendarWriter`, который записывает в указанный поток с параметрами по умолчанию. |
| [CalendarWriter](calendarwriter/#constructor_2)(string) | Инициализирует новый экземпляр класса `CalendarWriter`, который создаёт указанный файл с параметрами по умолчанию. |
| [CalendarWriter](calendarwriter/#constructor_1)(Stream, AppointmentIcsSaveOptions) | Инициализирует новый экземпляр класса `CalendarWriter`, который записывает в указанный поток с заданными параметрами. |
| [CalendarWriter](calendarwriter/#constructor_3)(string, AppointmentIcsSaveOptions) | Инициализирует новый экземпляр класса `CalendarWriter`, который записывает в указанный файл с заданными параметрами. |

## Методы

| Имя | Описание |
| --- | --- |
| [Dispose](../../aspose.email.calendar/calendarwriter/dispose/)() | Закрывает базовый поток, включая поток, переданный конструктору. |
| [Write](../../aspose.email.calendar/calendarwriter/write/)(Appointment) | Записывает событие в календарь. |

## Замечания

Используйте этот класс для создания календаря, содержащего несколько событий, что [`Save`](../appointment/save/) не может сделать, поскольку каждый раз записывает полный календарь.

По умолчанию писатель начинает новый календарь. При установке [`CreateNew`](../appointmenticssaveoptions/createnew/) в `false` он добавляет события в конец существующего, поэтому события могут быть добавлены к ранее записанному календарю.

Освободите писатель после завершения работы; это также закрывает поток, включая поток, переданный в конструктор.

## Примеры

Этот пример демонстрирует, как генерировать и записывать несколько встреч в файл ICS.

[C#]

```csharp
using (var writer = new CalendarWriter("MultipleEvents.ics"))
{
    // Сгенерировать и записать 10 встреч в файл ICS
    for (var i = 0; i < 10; i++)
    {
        var app = new Appointment(string.Empty, 
            DateTime.Now, 
            DateTime.Now, 
            "sender@domain.com", 
            "receiver@domain.com")
        {
            Description = "Appointment Example " + i,
            Summary = "Appointment: " + i
        };
        
        // Записать встречу в файл ICS
        writer.Write(app);
    }
}
```

[Visual Basic]

```csharp
Using writer As New CalendarWriter("MultipleEvents.ics")
    ' Generate and write 10 appointments to the ICS file
    For i As Integer = 0 To 9
        Dim app As New Appointment(String.Empty, DateTime.Now, DateTime.Now, "sender@domain.com", "receiver@domain.com") With {
            .Description = "Appointment Example " & i,
            .Summary = "Appointment: " & i
        }
        
        ' Write the appointment to the ICS file
        writer.Write(app)
    Next
End Using
```

### См. также

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


