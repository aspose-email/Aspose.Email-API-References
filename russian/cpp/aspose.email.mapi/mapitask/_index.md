---
title: "Aspose::Email::Mapi::MapiTask класс"
linktitle: "MapiTask"
articleTitle: "MapiTask"
second_title: "Aspose.Email for C++"
description: "Представляет элемент задачи MAPI."
type: docs
weight: 10
url: /ru/cpp/aspose.email.mapi/mapitask/
---

## MapiTask class

**Inherits:** Aspose::Email::Mapi::MapiMessageItemBase

Представляет элемент задачи MAPI.

Этот класс служит оболочкой для MapiMessage, упрощая процесс обработки информации о задаче из свойств MAPI. Он предоставляет более интуитивный интерфейс для доступа к данным задачи и их изменения в сообщении MAPI.

В следующем примере показано, как получить объект MapiTask из MapiMessage.

```csharp
var msg = MapiMessage.Load("task.msg");
 
// Проверьте, является ли загруженное сообщение поддерживаемым типом задачи
if (msg.SupportedType == MapiItemType.Task)
{
 // Преобразуйте сообщение MAPI в объект MapiTask
    var mapiTask = (MapiTask)msg.ToMapiMessageItem();
 
 // Отобразите некоторую информацию о задаче
    Console.WriteLine(mapiTask.Subject);
    Console.WriteLine(mapiTask.DueDate);
}
```

```vb
Dim msg = MapiMessage.Load("task.msg")
 
' Check if the loaded message is a supported task type
If msg.SupportedType = MapiItemType.Task Then
    ' Convert the MAPI message to a MapiTask object
    Dim mapiTask = DirectCast(msg.ToMapiMessageItem(), MapiTask)
 
 ' Display some task info
    Console.WriteLine(mapiTask.Subject)
    Console.WriteLine(mapiTask.DueDate)
End If
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiTask (3 overloads)](./mapitask/) | Инициализирует новый экземпляр класса MapiTask. |

## Методы

| Имя | Описание |
| --- | --- |
| [ConvertToMapiMessage](./converttomapimessage/) | Преобразует объект задачи в сообщение MAPI |
| [FromVTodo (4 overloads)](./fromvtodo/) | Создаёт экземпляр MapiTask из указанного потока. |
| [get_AcceptanceState](./get_acceptancestate/) | Получает состояние принятия задачи. |
| [get_ActualEffort](./get_actualeffort/) | Получает количество минут, которые пользователь фактически потратил на работу над задачей. |
| [get_Attachments](./get_attachments/) | Получает коллекцию вложений. |
| [get_DateCompleted](./get_datecompleted/) | Получает дату, когда пользователь завершил работу над задачей. |
| [get_DueDate](./get_duedate/) | Получает дату, к которой пользователь ожидает завершения работы над задачей. |
| [get_EstimatedEffort](./get_estimatedeffort/) | Получает количество минут, которое пользователь планирует потратить на задачу. |
| [get_Flags](./get_flags/) | Получает флаги индикации объекта Task. |
| [get_History](./get_history/) | Получает тип изменения, последнего внесённого в объект Task. |
| [get_LastUpdate](./get_lastupdate/) | Получает дату и время последнего изменения объекта Task. |
| [get_Mode](./get_mode/) | Получает статус назначения объекта Task. |
| [get_PercentComplete](./get_percentcomplete/) | Получает прогресс, достигнутый пользователем в задаче. |
| [get_Priority](./get_priority/) | Получает текущий приоритет объекта Task. |
| [get_Recurrence](./get_recurrence/) | Получает свойства повторения. |
| [get_ReminderFileParameter](./get_reminderfileparameter/) | Указывает полный путь к звуку, который клиент ДОЛЖЕН воспроизводить, когда напоминание просрочено. |
| [get_ReminderSet](./get_reminderset/) | Получает значение, указывающее, установлен ли напоминание для объекта |
| [get_ReminderTime](./get_remindertime/) | Получает начальное время сигнала для напоминания |
| [get_StartDate](./get_startdate/) | Получает дату, когда пользователь ожидает начало работы над задачей. |
| [get_State](./get_state/) | Получает текущее состояние назначения объекта Task. |
| [get_Status](./get_status/) | Получает статус прогресса пользователя по задаче. |
| [get_Users](./get_users/) | Получает информацию о пользователях задачи. |
| [GetsFlags](./getsflags/) | Получает флаги. |
| [GetUnderlyingMessage](./getunderlyingmessage/) | Извлекает базовый объект MapiMessage. |
| [Save (2 overloads)](./save/) | Сохраняет этот MapiTask в указанный поток, используя заданный формат. |
| [set_AcceptanceState](./set_acceptancestate/) | Устанавливает состояние принятия задачи. |
| [set_ActualEffort](./set_actualeffort/) | Устанавливает количество минут, которое пользователь фактически потратил на работу над задачей. |
| [set_DateCompleted](./set_datecompleted/) | Устанавливает дату, когда пользователь завершил работу над задачей. |
| [set_DueDate](./set_duedate/) | Устанавливает дату, к которой пользователь ожидает завершения работы над задачей. |
| [set_EstimatedEffort](./set_estimatedeffort/) | Устанавливает количество минут, которое пользователь планирует потратить на задачу. |
| [set_Flags](./set_flags/) | Получает флаги индикации объекта Task. |
| [set_History](./set_history/) | Устанавливает тип изменения, последнего внесённого в объект Task. |
| [set_LastUpdate](./set_lastupdate/) | Устанавливает дату и время последнего изменения объекта Task. |
| [set_Mode](./set_mode/) | Устанавливает статус назначения объекта Task. |
| [set_PercentComplete](./set_percentcomplete/) | Устанавливает прогресс, достигнутый пользователем в задаче. |
| [set_Priority](./set_priority/) | Устанавливает текущий приоритет объекта Task. |
| [set_Recurrence](./set_recurrence/) | Устанавливает свойства повторения. |
| [set_ReminderFileParameter](./set_reminderfileparameter/) | Указывает полный путь к звуку, который клиент ДОЛЖЕН воспроизводить, когда напоминание просрочено. |
| [set_ReminderSet](./set_reminderset/) | Устанавливает значение, указывающее, установлен ли напоминание для объекта |
| [set_ReminderTime](./set_remindertime/) | Устанавливает начальное время сигнала для напоминания |
| [set_StartDate](./set_startdate/) | Устанавливает дату, с которой пользователь планирует начать работу над задачей. |
| [set_State](./set_state/) | Устанавливает текущее состояние назначения объекта Task. |
| [set_Status](./set_status/) | Устанавливает статус прогресса пользователя по задаче. |
| [set_Users](./set_users/) | Устанавливает информацию о пользователях задачи. |
| [ToIcalendar](./toicalendar/) |  |
| [Aspose::Email::Tools::TaskConverter](./asposeemailtoolstaskconverter/) |  |

