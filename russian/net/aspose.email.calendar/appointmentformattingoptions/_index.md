---
title: "Класс AppointmentFormattingOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Calendar.AppointmentFormattingOptions класс. Шаблоны, которые GetAppointmentText использует для отображения деталей встречи в виде простого текста или HTML"
type: docs
weight: 460
url: /ru/net/aspose.email.calendar/appointmentformattingoptions/
---
## AppointmentFormattingOptions class

Шаблоны, которые [`GetAppointmentText`](../appointment/getappointmenttext/) использует для отображения деталей встречи в виде простого текста или HTML.

```csharp
public class AppointmentFormattingOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [AppointmentFormattingOptions](appointmentformattingoptions/)() | Инициализирует новый экземпляр класса `AppointmentFormattingOptions` с шаблонами простого текста. |

## Свойства

| Имя | Описание |
| --- | --- |
| [CssStyles](../../aspose.email.calendar/appointmentformattingoptions/cssstyles/) { get; set; } | Получает или задает разметку, добавляемую в head HTML‑вывода, обычно элемент `<style>`. |
| [DescriptionFormat](../../aspose.email.calendar/appointmentformattingoptions/descriptionformat/) { get; set; } | Получает или задает шаблон для описания. |
| [EndDateFormat](../../aspose.email.calendar/appointmentformattingoptions/enddateformat/) { get; set; } | Получает или задает шаблон для даты и времени окончания. |
| [IsTextFormat](../../aspose.email.calendar/appointmentformattingoptions/istextformat/) { get; } | Получает значение, указывающее, генерируют ли шаблоны простой текст вместо HTML. |
| [LocationFormat](../../aspose.email.calendar/appointmentformattingoptions/locationformat/) { get; set; } | Получает или задает шаблон для места проведения. |
| [OrganizerFormat](../../aspose.email.calendar/appointmentformattingoptions/organizerformat/) { get; set; } | Получает или задает шаблон для организатора. |
| [StartDateFormat](../../aspose.email.calendar/appointmentformattingoptions/startdateformat/) { get; set; } | Получает или задает шаблон для даты и времени начала. |
| [TimezoneFormat](../../aspose.email.calendar/appointmentformattingoptions/timezoneformat/) { get; set; } | Получает или задает шаблон для часового пояса. |
| [TitleFormat](../../aspose.email.calendar/appointmentformattingoptions/titleformat/) { get; set; } | Получает или задает шаблон для заголовка (резюме встречи). |

## Методы

| Имя | Описание |
| --- | --- |
| static [CreateAsHtml](../../aspose.email.calendar/appointmentformattingoptions/createashtml/)() | Создаёт параметры форматирования с HTML‑шаблонами. |

## Замечания

Этот класс предоставляет гибкий способ настройки форматирования информации о встрече при преобразовании её в текст или HTML. Каждый шаблон представляет собой составную строку формата, которую можно настроить для включения определённых полей и форматирования.

Шаблоны используют индексные заполнители, такие как `{0}`, которые заменяются фактическими значениями, например местоположением, сводкой или датами. Шаблоны по умолчанию оптимизированы для читаемости в своих соответствующих форматах.

Используйте [`CreateAsHtml`](./createashtml/) для создания экземпляра с форматированием HTML, либо используйте конструктор по умолчанию для форматирования простого текста.

## Примеры

[C#]

```csharp
var appointment = new Appointment("Meeting", new DateTime(2026, 10, 31, 14, 0, 0), 
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);

// Использовать форматирование HTML
var htmlOptions = AppointmentFormattingOptions.CreateAsHtml();
string htmlText = appointment.GetAppointmentText(htmlOptions);

// Настроить шаблон
var textOptions = new AppointmentFormattingOptions();
textOptions.TitleFormat = "=== {0} ===";
textOptions.LocationFormat = "Where: {0}";
string text = appointment.GetAppointmentText(textOptions);
```

### См. также

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


