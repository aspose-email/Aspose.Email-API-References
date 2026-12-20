---
title: "Класс ExchangeTask"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.Exchange.WebService.ExchangeTask. Представляет информацию о задаче Exchange."
type: docs
weight: 2430
url: /ru/net/aspose.email.clients.exchange.webservice/exchangetask/
---
## ExchangeTask class

Представляет информацию о задаче Exchange.

```csharp
public sealed class ExchangeTask : Task
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ExchangeTask](exchangetask/)() | Инициализирует новый экземпляр класса `ExchangeTask`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [ActualWork](../../aspose.email.clients.exchange.webservice/exchangetask/actualwork/) { get; set; } | Получает или задает фактическое количество времени, затрачиваемого на задачу (минуты). |
| [Attachments](../../aspose.email.calendar/task/attachments/) { get; set; } | Получает или задаёт файлы, прикреплённые к задаче. |
| [Attendees](../../aspose.email.calendar/task/attendees/) { get; set; } | Получает или задаёт участников (исполнителей) задачи. |
| [BillingInformation](../../aspose.email.clients.exchange.webservice/exchangetask/billinginformation/) { get; set; } | Получает или задает информацию о выставлении счета для задачи. |
| [Body](../../aspose.email.calendar/task/body/) { get; set; } | Получает или задаёт текстовое тело задачи. |
| [Companies](../../aspose.email.clients.exchange.webservice/exchangetask/companies/) { get; set; } | Получает или задает коллекцию компаний, связанных с задачей. |
| [CompletionDate](../../aspose.email.clients.exchange.webservice/exchangetask/completiondate/) { get; set; } | Получает или задает дату, когда пользователь завершил работу над задачей. |
| [DueDate](../../aspose.email.calendar/task/duedate/) { get; set; } | Получает или задаёт дату, к которой пользователь ожидает завершения работы над задачей. |
| [HtmlBody](../../aspose.email.calendar/task/htmlbody/) { get; set; } | Получает или задаёт HTML‑тело задачи. |
| [IsBodyHtml](../../aspose.email.clients.exchange.webservice/exchangetask/isbodyhtml/) { get; set; } | Получает или задает значение, указывающее, является ли тело задачи в формате HTML. |
| [Location](../../aspose.email.calendar/task/location/) { get; set; } | Получает или задаёт место задачи. |
| [Method](../../aspose.email.calendar/task/method/) { get; set; } | Получает или задает метод iTIP задачи, например запрос или публикацию. |
| [Mileage](../../aspose.email.clients.exchange.webservice/exchangetask/mileage/) { get; set; } | Получает или задает пробег для задачи. |
| [Organizer](../../aspose.email.calendar/task/organizer/) { get; set; } | Получает или задает организатора задачи. |
| [PercentComplete](../../aspose.email.calendar/task/percentcomplete/) { get; set; } | Получает или задает степень выполнения задачи в процентах. |
| [Priority](../../aspose.email.calendar/task/priority/) { get; set; } | Получает или задает приоритет задачи. |
| [RecurrencePattern](../../aspose.email.clients.exchange.webservice/exchangetask/recurrencepattern/) { get; set; } | Получает или задает информацию о повторении для повторяющейся задачи. |
| [RelatedTo](../../aspose.email.calendar/task/relatedto/) { get; set; } | Получает или задает уникальный идентификатор связанного календарного элемента (свойство iCalendar RELATED-TO). |
| [ReminderDate](../../aspose.email.clients.exchange.webservice/exchangetask/reminderdate/) { get; set; } | Получает или задает дату напоминания о задаче. |
| [SequenceId](../../aspose.email.calendar/task/sequenceid/) { get; set; } | Получает или задает номер последовательности ревизии задачи (свойство iCalendar SEQUENCE). |
| [StartDate](../../aspose.email.calendar/task/startdate/) { get; set; } | Получает или задает дату начала задачи. |
| [Status](../../aspose.email.clients.exchange.webservice/exchangetask/status/) { get; set; } | Получает или задает статус задачи. (2 свойства) |
| [Subject](../../aspose.email.calendar/task/subject/) { get; set; } | Получает или задает тему задачи. |
| [TotalWork](../../aspose.email.clients.exchange.webservice/exchangetask/totalwork/) { get; set; } | Получает или задает общее количество работы, которое пользователь ожидает выполнить по задаче. |
| [UniqueId](../../aspose.email.calendar/task/uniqueid/) { get; set; } | Получает или задает уникальный идентификатор задачи (свойство iCalendar UID). |
| [UniqueUri](../../aspose.email.clients.exchange.webservice/exchangetask/uniqueuri/) { get; set; } | Получает или задает уникальный URI задачи. |

## Методы

| Имя | Описание |
| --- | --- |
| [Dispose](../../aspose.email.calendar/task/dispose/)() | Освобождает ресурсы, используемые задачей, включая её вложения. |
| [Request](../../aspose.email.calendar/task/request/)() | Создаёт запрос задачи для отправки по электронной почте. |
| virtual [Save](../../aspose.email.calendar/task/save/)(Stream) | Сохраняет задачу в поток в формате iCalendar (ICS). |
| virtual [Save](../../aspose.email.calendar/task/save/)(string) | Сохраняет задачу в файл iCalendar (ICS). |
| override [Save](../../aspose.email.clients.exchange.webservice/exchangetask/save/#save_2)(Stream, TaskSaveFormat) | Сохраняет текущий объект в указанный поток, используя заданный формат. |
| virtual [Save](../../aspose.email.calendar/task/save/)(Stream, TaskSaveOptions) | Сохраняет задачу в поток с указанными параметрами. |
| override [Save](../../aspose.email.clients.exchange.webservice/exchangetask/save/#save_5)(string, TaskSaveFormat) | Сохраняет текущий объект в файл, используя заданный формат. |
| virtual [Save](../../aspose.email.calendar/task/save/)(string, TaskSaveOptions) | Сохраняет задачу в файл с указанными параметрами. |

### См. также

* class [Task](../../aspose.email.calendar/task/)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../aspose.email.clients.exchange.webservice/)
* assembly [Aspose.Email](../../)


