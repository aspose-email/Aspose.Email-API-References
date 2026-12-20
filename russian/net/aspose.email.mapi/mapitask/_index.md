---
title: "Класс MapiTask"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MapiTask. Представляет элемент задачи MAPI"
type: docs
weight: 17630
url: /ru/net/aspose.email.mapi/mapitask/
---
## MapiTask class

Представляет элемент задачи MAPI.

```csharp
public class MapiTask : MapiMessageItemBase
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiTask](mapitask/#constructor)() | Инициализирует новый экземпляр класса `MapiTask`. |
| [MapiTask](mapitask/#constructor_1)(string, string, DateTime, DateTime) | Инициализирует новый экземпляр класса `MapiTask` с темой, телом и датами. |

## Свойства

| Имя | Описание |
| --- | --- |
| [AcceptanceState](../../aspose.email.mapi/mapitask/acceptancestate/) { get; set; } | Получает или задает, принял ли назначенный задачу или отклонил её. |
| [ActualEffort](../../aspose.email.mapi/mapitask/actualeffort/) { get; set; } | Получает или задает фактическое время, затраченное на задачу, в минутах. |
| [Attachments](../../aspose.email.mapi/mapitask/attachments/) { get; } | Получает вложения задачи. |
| [Billing](../../aspose.email.mapi/mapimessageitembase/billing/) { get; set; } | Получает или задает информацию о выставлении счета для элемента. |
| [Body](../../aspose.email.mapi/mapimessageitembase/body/) { get; set; } | Получает или задает тело элемента в виде простого текста. |
| [BodyHtml](../../aspose.email.mapi/mapimessageitembase/bodyhtml/) { get; } | Получает тело элемента в виде HTML, преобразованное из [`BodyRtf`](../mapimessageitembase/bodyrtf/); пустая строка, если нет RTF‑тела. |
| [BodyRtf](../../aspose.email.mapi/mapimessageitembase/bodyrtf/) { get; set; } | Получает или задает тело элемента в формате RTF. |
| [BodyType](../../aspose.email.mapi/mapimessageitembase/bodytype/) { get; } | Получает формат тела: обычный текст, HTML или RTF. |
| [Categories](../../aspose.email.mapi/mapimessageitembase/categories/) { get; set; } | Получает или задает категории элемента. |
| virtual [CodePage](../../aspose.email.mapi/mapipropertycontainer/codepage/) { get; } | Получает кодовую страницу ANSI‑строк объекта. |
| [Companies](../../aspose.email.mapi/mapimessageitembase/companies/) { get; set; } | Получает или задает названия компаний, связанных с элементом. |
| [DateCompleted](../../aspose.email.mapi/mapitask/datecompleted/) { get; set; } | Получает или задает дату завершения работы над задачей. |
| [DueDate](../../aspose.email.mapi/mapitask/duedate/) { get; set; } | Получает или задает дату выполнения задачи. |
| [EstimatedEffort](../../aspose.email.mapi/mapitask/estimatedeffort/) { get; set; } | Получает или задает ожидаемое время работы над задачей в минутах. |
| [Flags](../../aspose.email.mapi/mapitask/flags/) { get; } | Получает флаги задачи, такие как завершена или повторяющаяся. |
| [History](../../aspose.email.mapi/mapitask/history/) { get; set; } | Получает или задает последнее изменение задачи. |
| virtual [ItemId](../../aspose.email.mapi/mapimessageitembase/itemid/) { get; } | Получает идентификатор элемента на почтовом сервере для элементов, полученных с сервера; `null` в остальных случаях. |
| [LastUpdate](../../aspose.email.mapi/mapitask/lastupdate/) { get; set; } | Получает или задает дату и время последнего изменения задачи. |
| [MessageClass](../../aspose.email.mapi/mapimessageitembase/messageclass/) { get; set; } | Получает или задает класс сообщения элемента, например `IPM.Note` для электронного письма. Класс определяет тип элемента. |
| [Mileage](../../aspose.email.mapi/mapimessageitembase/mileage/) { get; set; } | Получает или задает информацию о пробеге элемента. |
| [Mode](../../aspose.email.mapi/mapitask/mode/) { get; set; } | Получает или задает статус назначения задачи. |
| [NamedProperties](../../aspose.email.mapi/mapimessageitembase/namedproperties/) { get; } | Получает именованные свойства элемента. |
| [NamedPropertyMapping](../../aspose.email.mapi/mapimessageitembase/namedpropertymapping/) { get; } | Получает сопоставление между именованными свойствами и тегами, под которыми они хранятся. |
| [PercentComplete](../../aspose.email.mapi/mapitask/percentcomplete/) { get; set; } | Получает или задает прогресс задачи от 0 до 100 процентов. |
| [Priority](../../aspose.email.mapi/mapitask/priority/) { get; set; } | Получает или задает приоритет задачи. |
| virtual [Properties](../../aspose.email.mapi/mapipropertycontainer/properties/) { get; } | Получает все свойства объекта. |
| [PropertyStream](../../aspose.email.mapi/mapimessageitembase/propertystream/) { get; } | Получает поток свойств элемента. |
| [Recipients](../../aspose.email.mapi/mapimessageitembase/recipients/) { get; set; } | Получает или задает получателей элемента. |
| [Recurrence](../../aspose.email.mapi/mapitask/recurrence/) { get; set; } | Получает или задает повторяемость задачи; `null` для одиночной задачи. |
| [ReminderFileParameter](../../aspose.email.mapi/mapitask/reminderfileparameter/) { get; set; } | Получает или задает полный путь к звуковому файлу, который воспроизводится, когда наступает напоминание. |
| [ReminderSet](../../aspose.email.mapi/mapitask/reminderset/) { get; set; } | Получает или задает значение, указывающее, установлено ли напоминание. |
| [ReminderTime](../../aspose.email.mapi/mapitask/remindertime/) { get; set; } | Получает или задает дату и время напоминания. |
| [Sensitivity](../../aspose.email.mapi/mapimessageitembase/sensitivity/) { get; set; } | Получает или задает чувствительность элемента: normal, personal, private или confidential. |
| [StartDate](../../aspose.email.mapi/mapitask/startdate/) { get; set; } | Получает или задает дату начала работы над задачей. |
| [State](../../aspose.email.mapi/mapitask/state/) { get; set; } | Получает или задает состояние назначения задачи. |
| [Status](../../aspose.email.mapi/mapitask/status/) { get; set; } | Получает или задает статус прогресса задачи: not started, in progress, complete и т.д. |
| [Subject](../../aspose.email.mapi/mapimessageitembase/subject/) { get; set; } | Получает или задает тему сообщения. |
| [SubjectPrefix](../../aspose.email.mapi/mapimessageitembase/subjectprefix/) { get; } | Получает префикс темы, например `RE: ` или `FW: `. |
| [SubStorages](../../aspose.email.mapi/mapimessageitembase/substorages/) { get; } | Получает подхранилища элемента. |
| [SupportedType](../../aspose.email.mapi/mapimessageitembase/supportedtype/) { get; } | Получает тип элемента, определяемый его классом сообщения. |
| [Users](../../aspose.email.mapi/mapitask/users/) { get; set; } | Получает или задает участников задачи: owner, assigner, delegator и т.д. |

## Методы

| Имя | Описание |
| --- | --- |
| static [FromVTodo](../../aspose.email.mapi/mapitask/fromvtodo/#fromvtodo)(Stream) | Загружает задачу из потока, содержащего iCalendar VTODO. |
| static [FromVTodo](../../aspose.email.mapi/mapitask/fromvtodo/#fromvtodo_2)(string) | Загружает задачу из файла iCalendar (.ics) с VTODO. |
| static [FromVTodo](../../aspose.email.mapi/mapitask/fromvtodo/#fromvtodo_1)(Stream, bool) | Загружает задачу из потока, содержащего iCalendar VTODO, при необходимости определяя кодировку. |
| static [FromVTodo](../../aspose.email.mapi/mapitask/fromvtodo/#fromvtodo_3)(string, bool) | Загружает задачу из файла iCalendar (.ics) с VTODO, при необходимости определяя кодировку. |
| static [Load](../../aspose.email.mapi/mapitask/load/#load)(Stream) | Загружает `MapiTask` из указанного потока. |
| static [Load](../../aspose.email.mapi/mapitask/load/#load_1)(string) | Загружает `MapiTask` из указанного файла. |
| virtual [Dispose](../../aspose.email.mapi/mapimessageitembase/dispose/)() | Освобождает ресурсы, используемые элементом. |
| override [GetProperty](../../aspose.email.mapi/mapimessageitembase/getproperty/)(PropertyDescriptor) | Получает MAPI‑свойство элемента по его дескриптору. |
| [GetPropertyBoolean](../../aspose.email.mapi/mapipropertycontainer/getpropertyboolean/)(long) | Получает значение свойства как Boolean. |
| [GetPropertyBytes](../../aspose.email.mapi/mapipropertycontainer/getpropertybytes/)(long) | Получает значение свойства как массив байтов. |
| [GetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/getpropertydatetime/)(long) | Получает значение свойства как дату и время. |
| [GetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/getpropertyint32/)(long) | Получает значение свойства как 32‑битное целое число. |
| [GetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/getpropertylong/)(long) | Получает значение свойства как 64‑битное целое число. |
| [GetPropertyShort](../../aspose.email.mapi/mapipropertycontainer/getpropertyshort/)(long) | Получает значение свойства как 16‑битное целое число. |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long) | Получает значение свойства как строку. |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long, int) | Получает значение свойства как строку, декодируя ANSI‑строку с указанной кодовой страницей. |
| [GetUnderlyingMessage](../../aspose.email.mapi/mapitask/getunderlyingmessage/)() | Получает базовый объект MapiMessage. |
| [IsStoreUnicodeOk](../../aspose.email.mapi/mapipropertycontainer/isstoreunicodeok/)() | Определяет, хранятся ли строковые свойства объекта в Unicode. |
| [RemoveProperty](../../aspose.email.mapi/mapimessageitembase/removeproperty/)(long) | Удаляет свойство из элемента, включая его сопоставление именованных свойств. |
| [Save](../../aspose.email.mapi/mapitask/save/#save)(Stream) | Сохраняет этот `MapiTask` в указанный поток. |
| [Save](../../aspose.email.mapi/mapitask/save/#save_2)(string) | Сохраняет этот `MapiTask` в указанный файл. |
| [Save](../../aspose.email.mapi/mapitask/save/#save_1)(Stream, TaskSaveFormat) | Сохраняет задачу в поток в указанном формате. Поддерживается только MSG. |
| [Save](../../aspose.email.mapi/mapitask/save/#save_3)(string, TaskSaveFormat) | Сохраняет задачу в файл в указанном формате. Поддерживается только MSG. |
| [SaveAsync](../../aspose.email.mapi/mapitask/saveasync/#saveasync_1)(Stream, CancellationToken) | Асинхронно сохраняет этот `MapiTask` в указанный поток. Поддерживаемый формат сохранения — MSG. |
| [SaveAsync](../../aspose.email.mapi/mapitask/saveasync/#saveasync_3)(string, CancellationToken) | Асинхронно сохраняет этот `MapiTask` в файл. Поддерживаемый формат сохранения — MSG. |
| [SaveAsync](../../aspose.email.mapi/mapitask/saveasync/#saveasync)(Stream, TaskSaveFormat, CancellationToken) | Асинхронно сохраняет этот `MapiTask` в указанный поток, используя указанный формат. Поддерживаемый формат сохранения — MSG. |
| [SaveAsync](../../aspose.email.mapi/mapitask/saveasync/#saveasync_2)(string, TaskSaveFormat, CancellationToken) | Асинхронно сохраняет этот `MapiTask` в файл, используя указанный формат. Поддерживаемый формат сохранения — MSG. |
| virtual [SetBodyContent](../../aspose.email.mapi/mapimessageitembase/setbodycontent/)(string, BodyContentType) | Устанавливает тело элемента в указанном формате. |
| virtual [SetBodyContent](../../aspose.email.mapi/mapimessageitembase/setbodycontent/)(string, BodyContentType, bool) | Устанавливает тело элемента в указанном формате, при необходимости сжимая его. |
| [SetBodyRtf](../../aspose.email.mapi/mapimessageitembase/setbodyrtf/)(string, bool) | Устанавливает тело элемента в формате RTF, при необходимости сжимая его. |
| [SetMessageFlags](../../aspose.email.mapi/mapimessageitembase/setmessageflags/)(MapiMessageFlags) | Устанавливает флаги сообщения, такие как прочитано или неотправлено. |
| virtual [SetProperty](../../aspose.email.mapi/mapipropertycontainer/setproperty/)(MapiProperty) | Добавляет свойство или заменяет свойство с тем же тегом. |
| override [SetProperty](../../aspose.email.mapi/mapimessageitembase/setproperty/)(PropertyDescriptor, object) | Устанавливает значение свойства MAPI элемента. |
| [TryGetPropertyData](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydata/)(long) | Получает значение свойства как массив байтов. |
| [TryGetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydatetime/)(long, ref DateTime) | Получает значение свойства как дату и время, если свойство существует. |
| [TryGetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/trygetpropertyint32/)(long, ref int) | Получает значение свойства как 32‑битное целое число, если свойство существует. |
| [TryGetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/trygetpropertylong/)(long, ref long) | Получает значение свойства как 64‑битное целое число, если свойство существует. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long) | Получает значение свойства как строку. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, int) | Получает значение свойства как строку, декодируя ANSI‑строку с указанной кодовой страницей. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string) | Получает значение свойства как строку, если свойство существует. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string, int) | Получает значение свойства как строку, если свойство существует, декодируя ANSI‑строку с указанной кодовой страницей. |
| static [FromVTodoAsync](../../aspose.email.mapi/mapitask/fromvtodoasync/#fromvtodoasync_1)(Stream, CancellationToken) | Асинхронно создает экземпляр MapiTask из указанного потока. |
| static [FromVTodoAsync](../../aspose.email.mapi/mapitask/fromvtodoasync/#fromvtodoasync_3)(string, CancellationToken) | Асинхронно создает экземпляр MapiTask из указанного файла .ics. |
| static [FromVTodoAsync](../../aspose.email.mapi/mapitask/fromvtodoasync/#fromvtodoasync)(Stream, bool, CancellationToken) | Асинхронно создает экземпляр MapiTask из указанного потока. |
| static [FromVTodoAsync](../../aspose.email.mapi/mapitask/fromvtodoasync/#fromvtodoasync_2)(string, bool, CancellationToken) | Асинхронно создает экземпляр MapiTask из указанного файла .ics. |
| static [LoadAsync](../../aspose.email.mapi/mapitask/loadasync/#loadasync)(Stream, CancellationToken) | Асинхронно загружает `MapiTask` из указанного потока. |
| static [LoadAsync](../../aspose.email.mapi/mapitask/loadasync/#loadasync_1)(string, CancellationToken) | Асинхронно загружает `MapiTask` из указанного файла. |

## Замечания

Этот класс служит оболочкой для [`MapiMessage`](../mapimessage/), упрощая процесс обработки информации о задачах из свойств MAPI. Он предоставляет более интуитивный интерфейс для доступа и манипулирования данными задачи внутри сообщения MAPI.

## Примеры

В следующем примере показано, как получить объект `MapiTask` из [`MapiMessage`](../mapimessage/).

[C#]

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

[Visual Basic]

```csharp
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

### См. также

* class [MapiMessageItemBase](../mapimessageitembase/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


