---
title: "Класс AppointmentIcsSaveOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Calendar.AppointmentIcsSaveOptions. Представляет параметры сохранения встречи или мероприятия в файл iCalendar формата ICS"
type: docs
weight: 470
url: /ru/net/aspose.email.calendar/appointmenticssaveoptions/
---
## AppointmentIcsSaveOptions class

Представляет параметры сохранения встречи или совещания в файл ICS (iCalendar).

```csharp
public sealed class AppointmentIcsSaveOptions : AppointmentSaveOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [AppointmentIcsSaveOptions](appointmenticssaveoptions/#constructor)() | Инициализирует новый экземпляр класса `AppointmentIcsSaveOptions` с настройками по умолчанию. |
| [AppointmentIcsSaveOptions](appointmenticssaveoptions/#constructor_1)(AppointmentAction) | Инициализирует новый экземпляр класса `AppointmentIcsSaveOptions` для указанного действия. |

## Свойства

| Имя | Описание |
| --- | --- |
| static [Default](../../aspose.email.calendar/appointmenticssaveoptions/default/) { get; } | Возвращает новый экземпляр параметров сохранения iCalendar по умолчанию, где `Action` установлено в `AppointmentAction.Create`. |
| [Action](../../aspose.email.calendar/appointmenticssaveoptions/action/) { get; set; } | Получает или задает, сохраняется ли событие как новое, как обновление или как отмена. Значение по умолчанию — `AppointmentAction.Create`. |
| [CreateNew](../../aspose.email.calendar/appointmenticssaveoptions/createnew/) { get; set; } | Получает или задает, создавать ли новый календарь (`true`, значение по умолчанию) или добавлять событие в конец существующего (`false`). |
| [EndTimeZone](../../aspose.email.calendar/appointmenticssaveoptions/endtimezone/) { get; set; } | Получает или задает часовой пояс для окончания события. При установке он назначается свойству `EndTimeZone` каждой записанной встречи. |
| [MethodType](../../aspose.email.calendar/appointmenticssaveoptions/methodtype/) { get; set; } | Получает или задает METHOD iCalendar для записи. `AppointmentMethodType.None`, значение по умолчанию, сохраняет `MethodType` встречи. |
| [ProductId](../../aspose.email.calendar/appointmenticssaveoptions/productid/) { get; set; } | Получает или задает идентификатор продукта, создающего календарь (свойство iCalendar PRODID). |
| [SaveFormat](../../aspose.email.calendar/appointmentsaveoptions/saveformat/) { get; } | Получает формат, в который будет сохранена встреча. |
| [SequenceId](../../aspose.email.calendar/appointmenticssaveoptions/sequenceid/) { get; set; } | Получает или задает номер последовательности для записи (свойство iCalendar SEQUENCE). Отрицательное значение, значение по умолчанию, сохраняет `SequenceId` встречи. |
| [StartTimeZone](../../aspose.email.calendar/appointmenticssaveoptions/starttimezone/) { get; set; } | Получает или задает часовой пояс для начала события. При установке он назначается свойству `StartTimeZone` каждой записанной встречи. |

## Замечания

Класс `AppointmentIcsSaveOptions` позволяет задавать различные параметры, контролирующие способ сохранения встреч или совещаний в файл iCalendar. Эти параметры включают настройку режима создания, указание типа метода, идентификатора продукта и действия, выполняемого при сохранении файла.

Используйте [`CreateNew`](./createnew/) для выбора между записью нового календаря и добавлением события к существующему, что позволяет создать календарь, содержащий несколько событий.

Чтобы вместо этого сохранить встречу как сообщение Outlook, используйте [`AppointmentMsgSaveOptions`](../appointmentmsgsaveoptions/).

## Примеры

Этот пример демонстрирует, как создать и сохранить совещание в файл ICS с использованием `AppointmentIcsSaveOptions`.

[C#]

```csharp
// Создать новую встречу для совещания
var meeting = new Appointment(
    "Meeting Room 3 at Office Headquarters",  // Location
    "Monthly Meeting",                        // Summary
    "Please confirm your availability.",      // Description
    new DateTime(2015, 2, 8, 13, 0, 0),       // Start date
    new DateTime(2015, 2, 8, 14, 0, 0),       // End date
    "from@domain.com",                        // Organizer
    "attendees@domain.com");                  // Attendees

// Установить параметры сохранения для файла ICS
var saveOptions = new AppointmentIcsSaveOptions
{
    CreateNew = true,
    MethodType = AppointmentMethodType.Request,
    ProductId = "Aspose.Email",
    Action = AppointmentAction.Create
};

// Сохранить совещание в файл ICS
meeting.Save("meeting.ics", saveOptions);
```

[Visual Basic]

```csharp
' Create a new appointment for a meeting
Dim meeting As New Appointment(
    "Meeting Room 3 at Office Headquarters",  ' Location
    "Monthly Meeting",                        ' Summary
    "Please confirm your availability.",      ' Description
    New DateTime(2015, 2, 8, 13, 0, 0),       ' Start date
    New DateTime(2015, 2, 8, 14, 0, 0),       ' End date
    "from@domain.com",                        ' Organizer
    "attendees@domain.com")                   ' Attendees

' Set the save options for ICS file
Dim saveOptions As New AppointmentIcsSaveOptions With {
    .CreateNew = True,
    .MethodType = AppointmentMethodType.Request,
    .ProductId = "Aspose.Email",
    .Action = AppointmentAction.Create
}

' Save the meeting to an ICS file
meeting.Save("meeting.ics", saveOptions)
```

### См. также

* class [AppointmentSaveOptions](../appointmentsaveoptions/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


