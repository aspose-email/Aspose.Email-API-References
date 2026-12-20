---
title: "Класс Task"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Calendar.Task. Представляет задачу как компонент iCalendar VTODO, который может быть прочитан из iCalendar и сохранён в iCalendar или Outlook MSG"
type: docs
weight: 880
url: /ru/net/aspose.email.calendar/task/
---
## Task class

Представляет задачу (компонент iCalendar VTODO), которую можно прочитать из iCalendar и сохранить в iCalendar или Outlook MSG.

```csharp
public class Task : IDisposable
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Task](task/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Attachments](../../aspose.email.calendar/task/attachments/) { get; set; } | Получает или задаёт файлы, прикреплённые к задаче. |
| [Attendees](../../aspose.email.calendar/task/attendees/) { get; set; } | Получает или задаёт участников (исполнителей) задачи. |
| [Body](../../aspose.email.calendar/task/body/) { get; set; } | Получает или задаёт текстовое тело задачи. |
| [DueDate](../../aspose.email.calendar/task/duedate/) { get; set; } | Получает или задаёт дату, к которой пользователь ожидает завершения работы над задачей. |
| [HtmlBody](../../aspose.email.calendar/task/htmlbody/) { get; set; } | Получает или задаёт HTML‑тело задачи. |
| [Location](../../aspose.email.calendar/task/location/) { get; set; } | Получает или задаёт место задачи. |
| [Method](../../aspose.email.calendar/task/method/) { get; set; } | Получает или задает метод iTIP задачи, например запрос или публикацию. |
| [Organizer](../../aspose.email.calendar/task/organizer/) { get; set; } | Получает или задает организатора задачи. |
| [PercentComplete](../../aspose.email.calendar/task/percentcomplete/) { get; set; } | Получает или задает степень выполнения задачи в процентах. |
| [Priority](../../aspose.email.calendar/task/priority/) { get; set; } | Получает или задает приоритет задачи. |
| [RelatedTo](../../aspose.email.calendar/task/relatedto/) { get; set; } | Получает или задает уникальный идентификатор связанного календарного элемента (свойство iCalendar RELATED-TO). |
| [SequenceId](../../aspose.email.calendar/task/sequenceid/) { get; set; } | Получает или задает номер последовательности ревизии задачи (свойство iCalendar SEQUENCE). |
| [StartDate](../../aspose.email.calendar/task/startdate/) { get; set; } | Получает или задает дату начала задачи. |
| [Status](../../aspose.email.calendar/task/status/) { get; set; } | Получает или задает статус прогресса пользователя по задаче. |
| [Subject](../../aspose.email.calendar/task/subject/) { get; set; } | Получает или задает тему задачи. |
| [UniqueId](../../aspose.email.calendar/task/uniqueid/) { get; set; } | Получает или задает уникальный идентификатор задачи (свойство iCalendar UID). |

## Методы

| Имя | Описание |
| --- | --- |
| static [Load](../../aspose.email.calendar/task/load/#load)(Stream) | Загружает задачу из потока данных iCalendar (ICS). |
| static [Load](../../aspose.email.calendar/task/load/#load_1)(string) | Загружает задачу из файла iCalendar (ICS). |
| [Dispose](../../aspose.email.calendar/task/dispose/)() | Освобождает ресурсы, используемые задачей, включая её вложения. |
| [Request](../../aspose.email.calendar/task/request/)() | Создаёт запрос задачи для отправки по электронной почте. |
| virtual [Save](../../aspose.email.calendar/task/save/#save)(Stream) | Сохраняет задачу в поток в формате iCalendar (ICS). |
| virtual [Save](../../aspose.email.calendar/task/save/#save_3)(string) | Сохраняет задачу в файл iCalendar (ICS). |
| virtual [Save](../../aspose.email.calendar/task/save/#save_1)(Stream, TaskSaveOptions) | Сохраняет задачу в поток с указанными параметрами. |
| virtual [Save](../../aspose.email.calendar/task/save/#save_4)(string, TaskSaveOptions) | Сохраняет задачу в файл с указанными параметрами. |

## Замечания

Задача описывает работу, которую необходимо выполнить: о чём она, когда начинается, когда должна быть завершена, кто за неё отвечает и насколько она продвинулась. В отличие от [`Appointment`](../appointment/), она не занимает период в календаре и не делает владельца занятым.

Используйте [`Load`](./load/) для чтения задачи из файла ICS и [`Save`](./save/) для записи её обратно, либо как iCalendar ([`TaskIcsSaveOptions`](../taskicssaveoptions/)), либо как сообщение Outlook ([`TaskMsgSaveOptions`](../taskmsgsaveoptions/)). Чтобы отправить задачу по электронной почте, добавьте [`AlternateView`](../../aspose.email/alternateview/), возвращаемый методом [`Request`](./request/), к объекту [`MailMessage`](../../aspose.email/mailmessage/).

Класс владеет своими [`Attachments`](./attachments/), поэтому освобождайте экземпляр, когда он больше не нужен.

## Примеры

В этом примере создаётся задача, назначается и сохраняется в файл ICS.

[C#]

```csharp
using (var task = new Task())
{
    task.Subject = "Review the API documentation";
    task.StartDate = new DateTime(2026, 10, 31);
    task.DueDate = new DateTime(2026, 11, 7);
    task.Status = TaskStatus.InProgress;
    task.PercentComplete = 25;
    task.Organizer = new MailAddress("organizer@domain.com");
    task.Attendees = new MailAddressCollection();
    task.Attendees.Add(new MailAddress("assignee@domain.com"));

    task.Save("task.ics", new TaskIcsSaveOptions());
}
```

### См. также

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


