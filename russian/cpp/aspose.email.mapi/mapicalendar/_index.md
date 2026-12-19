---
title: "Класс Aspose::Email::Mapi::MapiCalendar"
linktitle: "MapiCalendar"
articleTitle: "MapiCalendar"
second_title: "Aspose.Email for C++"
description: "Представляет элемент календаря MAPI."
type: docs
weight: 10
url: /ru/cpp/aspose.email.mapi/mapicalendar/
---

## MapiCalendar class

**Inherits:** Aspose::Email::Mapi::MapiMessageItemBase

Представляет элемент календаря MAPI.

Этот класс служит обёрткой для MapiMessage, упрощая процесс обработки информации о календаре из свойств MAPI. Он предоставляет более интуитивный интерфейс для доступа к данным календаря и их изменениям внутри сообщения MAPI.

В следующем примере демонстрируется, как получить объект MapiCalendar из MapiMessage.

```csharp
var msg = MapiMessage.Load("calendar.msg");
 
// Проверьте, является ли загруженное сообщение поддерживаемым типом календаря
if (msg.SupportedType == MapiItemType.Calendar)
{
 // Преобразуйте сообщение MAPI в объект MapiCalendar
    var mapiCalendar = (MapiCalendar)msg.ToMapiMessageItem();
 
 // Отобразите некоторую информацию о календаре
    Console.WriteLine(mapiCalendar.Subject);
    Console.WriteLine(mapiCalendar.StartDate);
}
```

```vb
Dim msg = MapiMessage.Load("calendar.msg")
 
' Check if the loaded message is a supported calendar type
If msg.SupportedType = MapiItemType.Calendar Then
    ' Convert the MAPI message to a MapiCalendar object
    Dim mapiCalendar = DirectCast(msg.ToMapiMessageItem(), MapiCalendar)
 
 ' Display some calendar info
    Console.WriteLine(mapiCalendar.Subject)
    Console.WriteLine(mapiCalendar.StartDate)
End If
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiCalendar (8 overloads)](./mapicalendar/) | Инициализирует новый экземпляр класса MapiCalendar |

## Методы

| Имя | Описание |
| --- | --- |
| [ConvertToMapiMessage](./converttomapimessage/) | Преобразует объект задачи в сообщение MAPI |
| [Dispose](./dispose/) | Освобождает все ресурсы. |
| [get_AppointmentCounterProposal](./get_appointmentcounterproposal/) | Возвращает значение, указывающее, является ли объект Meeting Response контрпредложением. |
| [get_Attachments](./get_attachments/) | Возвращает коллекцию вложений. |
| [get_Attendees](./get_attendees/) | Возвращает участников |
| [get_AuxiliaryFlags](./get_auxiliaryflags/) | Возвращает вспомогательное состояние |
| [get_BusyStatus](./get_busystatus/) | Возвращает статус занятости |
| [get_ClientIntent](./get_clientintent/) | Возвращает действия, которые пользователь предпринял над этим объектом Meeting. |
| [get_EndDate](./get_enddate/) | Возвращает дату и время окончания события. Если дата не установлена, возвращается значение по умолчанию для DateTime. |
| [get_EndDateTimeZone](./get_enddatetimezone/) | Возвращает информацию о часовом поясе, указывающую часовой пояс свойства EndDate |
| [get_IsAllDay](./get_isallday/) | Возвращает значение, указывающее, является ли событие целодневным |
| [get_KeyWords](./get_keywords/) | Возвращает категории календарного объекта |
| [get_Location](./get_location/) | Возвращает местоположение события |
| [get_Organizer](./get_organizer/) | Получает организатора. |
| [get_Recurrence](./get_recurrence/) | Возвращает свойства повторения |
| [get_ReminderDelta](./get_reminderdelta/) | Возвращает интервал в минутах между временем, когда напоминание впервые просрочено, и временем начала объекта Calendar |
| [get_ReminderFileParameter](./get_reminderfileparameter/) | Указывает полный путь к звуку, который клиент ДОЛЖЕН воспроизводить, когда напоминание просрочено. |
| [get_ReminderSet](./get_reminderset/) | Получает значение, указывающее, установлен ли напоминание для объекта |
| [get_Sequence](./get_sequence/) | Возвращает номер последовательности |
| [get_StartDate](./get_startdate/) | Возвращает дату и время начала события. Если дата не установлена, возвращается значение по умолчанию для DateTime. |
| [get_StartDateTimeZone](./get_startdatetimezone/) | Возвращает информацию о часовом поясе, указывающую часовой пояс свойства StartDate |
| [get_State](./get_state/) | Получает состояние объекта календаря |
| [get_Uid](./get_uid/) | Получает уникальный идентификатор |
| [GetUnderlyingMessage](./getunderlyingmessage/) | Извлекает базовый объект MapiMessage. |
| [Save (6 overloads)](./save/) | Сохраняет объект календаря в файл в формате iCalendar, используя параметры сохранения по умолчанию |
| [set_AppointmentCounterProposal](./set_appointmentcounterproposal/) | Устанавливает значение, указывающее, является ли объект Meeting Response контрпредложением. |
| [set_Attendees](./set_attendees/) | Устанавливает участников |
| [set_AuxiliaryFlags](./set_auxiliaryflags/) | Устанавливает вспомогательное состояние |
| [set_BusyStatus](./set_busystatus/) | Устанавливает статус занятости |
| [set_ClientIntent](./set_clientintent/) | Устанавливает действия, выполненные пользователем над этим объектом Meeting. |
| [set_EndDate](./set_enddate/) | Устанавливает дату и время окончания события. Если дата не задана, возвращается значение по умолчанию для DateTime. |
| [set_EndDateTimeZone](./set_enddatetimezone/) | Устанавливает информацию о часовом поясе, указывающую часовой пояс свойства EndDate |
| [set_IsAllDay](./set_isallday/) | Устанавливает значение, указывающее, является ли событие целодневным |
| [set_KeyWords](./set_keywords/) | Устанавливает категории объекта календаря |
| [set_Location](./set_location/) | Устанавливает местоположение события |
| [set_Organizer](./set_organizer/) | Устанавливает организатора. |
| [set_Recurrence](./set_recurrence/) | Устанавливает свойства повторения |
| [set_ReminderDelta](./set_reminderdelta/) | Устанавливает интервал в минутах между временем, когда напоминание впервые просрочено, и временем начала объекта Calendar |
| [set_ReminderFileParameter](./set_reminderfileparameter/) | Указывает полный путь к звуку, который клиент ДОЛЖЕН воспроизводить, когда напоминание просрочено. |
| [set_ReminderSet](./set_reminderset/) | Устанавливает значение, указывающее, установлен ли напоминание для объекта |
| [set_Sequence](./set_sequence/) | Устанавливает номер последовательности |
| [set_StartDate](./set_startdate/) | Устанавливает дату и время начала события. Если дата не задана, возвращается значение по умолчанию для DateTime. |
| [set_StartDateTimeZone](./set_startdatetimezone/) | Устанавливает информацию о часовом поясе, указывающую часовой пояс свойства StartDate |
| [set_State](./set_state/) | Устанавливает состояние объекта календаря |
| [set_Uid](./set_uid/) | Получает уникальный идентификатор |
| [SetStateForced](./setstateforced/) | Устанавливает состояние объекта календаря, переопределяя любое поведение по умолчанию. |
| [ToIcalendar](./toicalendar/) | Преобразует этот MapiCalendar в CalendarObject |

