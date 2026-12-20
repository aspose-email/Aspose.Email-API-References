---
title: "Aspose.Email.Calendar"
second_title: "Aspose.Email для .NET справка по API"
description: "Создавайте, читайте и сохраняйте встречи, задачи и напоминания в форматах iCalendar (ICS) и Outlook MSG и преобразуйте их в запросы на встречу по электронной почте"
type: docs
weight: 50
url: /ru/net/aspose.email.calendar/
---
Создавайте, читайте и сохраняйте встречи, задачи и напоминания в форматах iCalendar (ICS) и Outlook MSG и преобразуйте их в запросы на встречу по электронной почте.

## Классы

| Класс | Описание |
| --- | --- |
| [Appointment](./appointment/) | Представляет событие календаря, например встречу или назначение, которое можно прочитать и сохранить в iCalendar (ICS) или Outlook MSG, либо отправить по электронной почте как запрос на встречу. |
| [AppointmentCollection](./appointmentcollection/) | Коллекция объектов [`Appointment`](../aspose.email.calendar/appointment/), которые можно обрабатывать как единое целое. |
| [AppointmentFormattingOptions](./appointmentformattingoptions/) | Шаблоны, которые [`GetAppointmentText`](../aspose.email.calendar/appointment/getappointmenttext/) использует для отображения деталей встречи в виде простого текста или HTML. |
| [AppointmentIcsSaveOptions](./appointmenticssaveoptions/) | Представляет параметры сохранения встречи или совещания в файл ICS (iCalendar). |
| [AppointmentLoadOptions](./appointmentloadoptions/) | Представляет параметры загрузки встречи из файла ICS (iCalendar). |
| [AppointmentMsgSaveOptions](./appointmentmsgsaveoptions/) | Представляет параметры сохранения встречи или совещания в виде файла сообщения Outlook (MSG). |
| [AppointmentReminder](./appointmentreminder/) | Представляет напоминание о событии (компонент iCalendar VALARM). |
| [AppointmentReminderCollection](./appointmentremindercollection/) | Коллекция объектов [`AppointmentReminder`](../aspose.email.calendar/appointmentreminder/), представляющих напоминания о встрече. |
| [AppointmentSaveOptions](./appointmentsaveoptions/) | Базовый класс для параметров сохранения встречи; используйте [`AppointmentIcsSaveOptions`](../aspose.email.calendar/appointmenticssaveoptions/) или [`AppointmentMsgSaveOptions`](../aspose.email.calendar/appointmentmsgsaveoptions/). |
| [CalendarReader](./calendarreader/) | Читает события iCalendar (ICS) файла или потока одно за другим. |
| [CalendarWriter](./calendarwriter/) | Записывает события в iCalendar (ICS) файл или поток, одно за другим. |
| [ReminderAttachment](./reminderattachment/) | Представляет файл, прикреплённый к напоминанию, например звук аудио‑напоминания, предоставляемый либо как встроенные данные, либо как URI. |
| [ReminderAttachmentCollection](./reminderattachmentcollection/) | Представляет список объектов [`ReminderAttachment`](../aspose.email.calendar/reminderattachment/), прикреплённых к напоминанию. |
| [ReminderAttendee](./reminderattendee/) | Представляет получателя email‑напоминания. |
| [ReminderAttendeeCollection](./reminderattendeecollection/) | Представляет список объектов [`ReminderAttendee`](../aspose.email.calendar/reminderattendee/), уведомляемых напоминанием. |
| [ReminderDuration](./reminderduration/) | Представляет длительность времени, используемую триггером напоминания или в качестве интервала повторения. |
| [ReminderTrigger](./remindertrigger/) | Определяет, когда срабатывает напоминание: в конкретную дату и время или в момент, относительный к началу или окончанию события. |
| [Task](./task/) | Представляет задачу (компонент iCalendar VTODO), которую можно прочитать из iCalendar и сохранить в iCalendar или Outlook MSG. |
| [TaskCollection](./taskcollection/) | Коллекция объектов [`Task`](../aspose.email.calendar/task/), которые можно обрабатывать как единое целое. |
| [TaskIcsSaveOptions](./taskicssaveoptions/) | Параметры сохранения задачи в формате iCalendar (ICS). |
| [TaskMsgSaveOptions](./taskmsgsaveoptions/) | Параметры сохранения задачи как сообщения Outlook (MSG). |
| [TaskSaveOptions](./tasksaveoptions/) | Базовый класс для параметров сохранения задачи; используйте [`TaskIcsSaveOptions`](../aspose.email.calendar/taskicssaveoptions/) или [`TaskMsgSaveOptions`](../aspose.email.calendar/taskmsgsaveoptions/). |
## Перечисление

| Перечисление | Описание |
| --- | --- |
| [AppointmentAction](./appointmentaction/) | Указывает, создаёт ли календарное сообщение, обновляет или отменяет событие. |
| [AppointmentClass](./appointmentclass/) | Определяет классификацию доступа к событию (свойство iCalendar CLASS). |
| [AppointmentFlags](./appointmentflags/) | Флаги, описывающие специальные характеристики встречи. |
| [AppointmentMethodType](./appointmentmethodtype/) | Определяет iCalendar METHOD календарного объекта, как указано в iTIP (RFC 5546). |
| [AppointmentSaveFormat](./appointmentsaveformat/) | Указывает форматы, в которых встреча может быть сохранена. |
| [AppointmentStatus](./appointmentstatus/) | Определяет общий статус подтверждения события (свойство iCalendar STATUS). |
| [AppointmentTransparency](./appointmenttransparency/) | Определяет, блокирует ли событие время в поиске свободного/занятого (свойство iCalendar TRANSP). |
| [MSBusyStatus](./msbusystatus/) | Определяет, как время события отображается в календаре, как используется в Microsoft Outlook и Exchange (свойство X-MICROSOFT-CDO-BUSYSTATUS). |
| [MSImportance](./msimportance/) | Определяет важность события, как используется в Microsoft Outlook и Exchange (свойство X-MICROSOFT-CDO-IMPORTANCE). |
| [MSIntendedStatus](./msintendedstatus/) | Определяет, как организатор хочет, чтобы участники отображали время встречи, как используется в Microsoft Outlook и Exchange (свойство X-MICROSOFT-CDO-INTENDEDSTATUS). |
| [ReminderAction](./reminderaction/) | Определяет, что происходит, когда срабатывает напоминание (свойство iCalendar ACTION). |
| [ReminderRelated](./reminderrelated/) | Определяет, измеряется ли относительный триггер напоминания от начала или от конца события. |
| [TaskStatus](./taskstatus/) | Определяет степень выполнения работы над задачей. |
| [TIPMethod](./tipmethod/) | Определяет методы iTIP (iCalendar Transport-Independent Interoperability Protocol), связанные с объектом. |


