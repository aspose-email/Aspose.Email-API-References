---
title: "Интерфейс IGraphClientAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Интерфейс Aspose.Email.Clients.Graph.IGraphClientAsync. Представляет интерфейс с асинхронными операциями для GraphClient"
type: docs
weight: 14690
url: /ru/net/aspose.email.clients.graph/igraphclientasync/
---
## IGraphClientAsync interface

Представляет интерфейс с асинхронными операциями для GraphClient.

```csharp
public interface IGraphClientAsync : IGraphClient
```

## Методы

| Имя | Описание |
| --- | --- |
| [CopyFolderAsync](../../aspose.email.clients.graph/igraphclientasync/copyfolderasync/)(string, string, CancellationToken) | Асинхронно копирует почтовую папку и её содержимое в другую почтовую папку. |
| [CopyMessageAsync](../../aspose.email.clients.graph/igraphclientasync/copymessageasync/)(string, string, CancellationToken) | Асинхронно копирует сообщение в новую родительскую папку. |
| [CopyNotebookAsync](../../aspose.email.clients.graph/igraphclientasync/copynotebookasync/)(string, string, string, CancellationToken) | Асинхронно копирует блокнот. |
| [CreateAttachmentAsync](../../aspose.email.clients.graph/igraphclientasync/createattachmentasync/)(string, MapiAttachment, CancellationToken) | Асинхронно создает вложение в указанном родительском элементе. |
| [CreateCalendarItemAsync](../../aspose.email.clients.graph/igraphclientasync/createcalendaritemasync/)(string, MapiCalendar, CancellationToken) | Асинхронно создает MapiCalendar в указанном календаре. |
| [CreateCategoryAsync](../../aspose.email.clients.graph/igraphclientasync/createcategoryasync/)(string, CategoryPreset, CancellationToken) | Асинхронно создает новую категорию Outlook. |
| [CreateContactAsync](../../aspose.email.clients.graph/igraphclientasync/createcontactasync/)(string, MapiContact, CancellationToken) | Асинхронно создает контакт в указанной папке. |
| [CreateFolderAsync](../../aspose.email.clients.graph/igraphclientasync/createfolderasync/#createfolderasync_1)(string, CancellationToken) | Асинхронно создает новую папку. |
| [CreateFolderAsync](../../aspose.email.clients.graph/igraphclientasync/createfolderasync/#createfolderasync)(string, string, CancellationToken) | Асинхронно создает новую папку внутри родительской папки. |
| [CreateMessageAsync](../../aspose.email.clients.graph/igraphclientasync/createmessageasync/#createmessageasync)(string, MailMessage, CancellationToken) | Асинхронно создает почтовое сообщение в указанной папке. |
| [CreateMessageAsync](../../aspose.email.clients.graph/igraphclientasync/createmessageasync/#createmessageasync_1)(string, MapiMessage, CancellationToken) | Асинхронно создает сообщение в указанной папке. |
| [CreateNotebookAsync](../../aspose.email.clients.graph/igraphclientasync/createnotebookasync/)(Notebook, CancellationToken) | Асинхронно создает блокнот. |
| [CreateOrUpdateOverrideAsync](../../aspose.email.clients.graph/igraphclientasync/createorupdateoverrideasync/#createorupdateoverrideasync)(ClassificationOverride, CancellationToken) | Асинхронно создает или обновляет переопределение классификации. |
| [CreateOrUpdateOverrideAsync](../../aspose.email.clients.graph/igraphclientasync/createorupdateoverrideasync/#createorupdateoverrideasync_1)(MailAddress, ClassificationType, CancellationToken) | Асинхронно создает или обновляет переопределение классификации для отправителя. |
| [CreateRuleAsync](../../aspose.email.clients.graph/igraphclientasync/createruleasync/)(InboxRule, CancellationToken) | Асинхронно создает правило входящих. |
| [CreateTaskAsync](../../aspose.email.clients.graph/igraphclientasync/createtaskasync/)(MapiTask, string, CancellationToken) | Асинхронно создает задачу в указанном списке задач. |
| [CreateTaskListAsync](../../aspose.email.clients.graph/igraphclientasync/createtasklistasync/)(TaskListInfo, CancellationToken) | Асинхронно создает список задач. |
| [DeleteAsync](../../aspose.email.clients.graph/igraphclientasync/deleteasync/)(string, CancellationToken) | Асинхронно удаляет объект по его идентификатору. |
| [DeleteAttachmentAsync](../../aspose.email.clients.graph/igraphclientasync/deleteattachmentasync/)(string, CancellationToken) | Асинхронно удаляет вложение по его идентификатору. |
| [DeleteTaskListAsync](../../aspose.email.clients.graph/igraphclientasync/deletetasklistasync/)(string, CancellationToken) | Асинхронно удаляет список задач по его идентификатору. |
| [FetchAttachmentAsync](../../aspose.email.clients.graph/igraphclientasync/fetchattachmentasync/)(string, CancellationToken) | Асинхронно получает вложение по его идентификатору. |
| [FetchCalendarItemAsync](../../aspose.email.clients.graph/igraphclientasync/fetchcalendaritemasync/)(string, CancellationToken) | Асинхронно получает MapiCalendar для указанного идентификатора. |
| [FetchCategoryAsync](../../aspose.email.clients.graph/igraphclientasync/fetchcategoryasync/)(string, CancellationToken) | Асинхронно получает категорию Outlook по её идентификатору. |
| [FetchContactAsync](../../aspose.email.clients.graph/igraphclientasync/fetchcontactasync/)(string, CancellationToken) | Асинхронно получает MapiContact для указанного идентификатора. |
| [FetchMessageAsync](../../aspose.email.clients.graph/igraphclientasync/fetchmessageasync/)(string, CancellationToken) | Асинхронно получает сообщение по его идентификатору. |
| [FetchNotebookAsync](../../aspose.email.clients.graph/igraphclientasync/fetchnotebookasync/)(string, CancellationToken) | Асинхронно получает блокнот по его идентификатору. |
| [FetchRuleAsync](../../aspose.email.clients.graph/igraphclientasync/fetchruleasync/)(string, CancellationToken) | Асинхронно получает правило входящих по его идентификатору. |
| [FetchTaskAsync](../../aspose.email.clients.graph/igraphclientasync/fetchtaskasync/)(string, CancellationToken) | Асинхронно получает задачу по её идентификатору. |
| [GetContactFolderAsync](../../aspose.email.clients.graph/igraphclientasync/getcontactfolderasync/)(CancellationToken) | Получает основную папку контактов. Этот метод требует наличия хотя бы одного контакта в основной папке контактов, иначе вернёт null. https://learn.microsoft.com/en-us/answers/questions/854621/how-to-get-folder-id-of-default-contacts-folder-wh |
| [GetFolderAsync](../../aspose.email.clients.graph/igraphclientasync/getfolderasync/)(string, CancellationToken) | Асинхронно получает папку по её идентификатору. |
| [GetOneNoteOperationStatusAsync](../../aspose.email.clients.graph/igraphclientasync/getonenoteoperationstatusasync/)(string, CancellationToken) | Асинхронно получает статус операции OneNote. |
| [GetTaskListAsync](../../aspose.email.clients.graph/igraphclientasync/gettasklistasync/)(string, CancellationToken) | Асинхронно получает список задач по его идентификатору. |
| [ListAttachmentsAsync](../../aspose.email.clients.graph/igraphclientasync/listattachmentsasync/)(string, ODataQueryBuilder, CancellationToken) | Асинхронно перечисляет вложения для указанного элемента. |
| [ListCalendarItemsAsync](../../aspose.email.clients.graph/igraphclientasync/listcalendaritemsasync/)(string, ODataQueryBuilder, CancellationToken) | Асинхронно перечисляет элементы MapiCalendar из календаря. |
| [ListCalendarsAsync](../../aspose.email.clients.graph/igraphclientasync/listcalendarsasync/)(ODataQueryBuilder, CancellationToken) | Асинхронно перечисляет элементы CalendarInfo. |
| [ListCategoriesAsync](../../aspose.email.clients.graph/igraphclientasync/listcategoriesasync/)(ODataQueryBuilder, CancellationToken) | Асинхронно перечисляет категории Outlook. |
| [ListContactFoldersAsync](../../aspose.email.clients.graph/igraphclientasync/listcontactfoldersasync/)(ODataQueryBuilder, CancellationToken) | Асинхронно получает коллекцию дочерних папок в корневой папке контактов. |
| [ListContactsAsync](../../aspose.email.clients.graph/igraphclientasync/listcontactsasync/)(string, ODataQueryBuilder, CancellationToken) | Асинхронно перечисляет MapiContact из родительской папки. |
| [ListFoldersAsync](../../aspose.email.clients.graph/igraphclientasync/listfoldersasync/#listfoldersasync)(ODataQueryBuilder, CancellationToken) | Асинхронно перечисляет папки из корневой папки. |
| [ListFoldersAsync](../../aspose.email.clients.graph/igraphclientasync/listfoldersasync/#listfoldersasync_1)(string, ODataQueryBuilder, CancellationToken) | Асинхронно перечисляет папки из родительской папки. |
| [ListMessagesAsync](../../aspose.email.clients.graph/igraphclientasync/listmessagesasync/#listmessagesasync_1)(string, ODataQueryBuilder, CancellationToken) | Асинхронно перечисляет MessageInfo из родительской папки. |
| [ListMessagesAsync](../../aspose.email.clients.graph/igraphclientasync/listmessagesasync/#listmessagesasync)(string, PageInfo, MailQuery, CancellationToken) | Асинхронно перечисляет MessageInfo из родительской папки с постраничным выводом и запросом. |
| [ListNotebooksAsync](../../aspose.email.clients.graph/igraphclientasync/listnotebooksasync/)(ODataQueryBuilder, CancellationToken) | Асинхронно перечисляет блокноты. |
| [ListOverridesAsync](../../aspose.email.clients.graph/igraphclientasync/listoverridesasync/)(ODataQueryBuilder, CancellationToken) | Асинхронно перечисляет переопределения классификации. |
| [ListRecentNotebooksAsync](../../aspose.email.clients.graph/igraphclientasync/listrecentnotebooksasync/)(bool, ODataQueryBuilder, CancellationToken) | Асинхронно перечисляет недавние блокноты. |
| [ListRulesAsync](../../aspose.email.clients.graph/igraphclientasync/listrulesasync/)(ODataQueryBuilder, CancellationToken) | Асинхронно перечисляет правила входящих. |
| [ListTaskListsAsync](../../aspose.email.clients.graph/igraphclientasync/listtasklistsasync/)(ODataQueryBuilder, CancellationToken) | Асинхронно перечисляет списки задач. |
| [ListTasksAsync](../../aspose.email.clients.graph/igraphclientasync/listtasksasync/)(string, ODataQueryBuilder, CancellationToken) | Асинхронно перечисляет задачи в указанном списке задач. |
| [MoveFolderAsync](../../aspose.email.clients.graph/igraphclientasync/movefolderasync/)(string, string, CancellationToken) | Асинхронно перемещает почтовую папку и её содержимое в другую почтовую папку. |
| [MoveMessageAsync](../../aspose.email.clients.graph/igraphclientasync/movemessageasync/)(string, string, CancellationToken) | Асинхронно перемещает сообщение в новую родительскую папку. |
| [SendAsMimeAsync](../../aspose.email.clients.graph/igraphclientasync/sendasmimeasync/)(MapiMessage, CancellationToken) | Асинхронно отправляет [`MapiMessage`](../../aspose.email.mapi/mapimessage/) в формате MIME. |
| [SendAsync](../../aspose.email.clients.graph/igraphclientasync/sendasync/#sendasync)(MailMessage, CancellationToken) | Асинхронно отправляет [`MailMessage`](../../aspose.email/mailmessage/). |
| [SendAsync](../../aspose.email.clients.graph/igraphclientasync/sendasync/#sendasync_2)(MapiMessage, CancellationToken) | Асинхронно отправляет [`MapiMessage`](../../aspose.email.mapi/mapimessage/). |
| [SendAsync](../../aspose.email.clients.graph/igraphclientasync/sendasync/#sendasync_3)(string, CancellationToken) | Асинхронно отправляет черновик сообщения по его идентификатору. |
| [SendAsync](../../aspose.email.clients.graph/igraphclientasync/sendasync/#sendasync_1)(MapiMessage, bool, CancellationToken) | Асинхронно отправляет [`MapiMessage`](../../aspose.email.mapi/mapimessage/) с возможностью сохранить в папку Отправленные. |
| [SetReadAsync](../../aspose.email.clients.graph/igraphclientasync/setreadasync/)(string, CancellationToken) | Асинхронно помечает сообщение как прочитанное по его идентификатору. |
| [UpdateCalendarItemAsync](../../aspose.email.clients.graph/igraphclientasync/updatecalendaritemasync/#updatecalendaritemasync_1)(MapiCalendar, CancellationToken) | Асинхронно создает MapiCalendar в указанном календаре. |
| [UpdateCalendarItemAsync](../../aspose.email.clients.graph/igraphclientasync/updatecalendaritemasync/#updatecalendaritemasync)(MapiCalendar, UpdateSettings, CancellationToken) | Асинхронно обновляет MapiCalendar. |
| [UpdateCategoryAsync](../../aspose.email.clients.graph/igraphclientasync/updatecategoryasync/)(OutlookCategory, CancellationToken) | Асинхронно обновляет категорию Outlook. |
| [UpdateContactAsync](../../aspose.email.clients.graph/igraphclientasync/updatecontactasync/)(MapiContact, CancellationToken) | Асинхронно обновляет контакт. |
| [UpdateFolderAsync](../../aspose.email.clients.graph/igraphclientasync/updatefolderasync/)(FolderInfo, CancellationToken) | Асинхронно обновляет папку. |
| [UpdateMessageAsync](../../aspose.email.clients.graph/igraphclientasync/updatemessageasync/#updatemessageasync_1)(MailMessage, CancellationToken) | Асинхронно обновляет почтовое сообщение. |
| [UpdateMessageAsync](../../aspose.email.clients.graph/igraphclientasync/updatemessageasync/#updatemessageasync_3)(MapiMessage, CancellationToken) | Асинхронно обновляет сообщение. |
| [UpdateMessageAsync](../../aspose.email.clients.graph/igraphclientasync/updatemessageasync/#updatemessageasync)(MailMessage, UpdateSettings, CancellationToken) | Асинхронно обновляет почтовое сообщение с необязательными параметрами обновления. |
| [UpdateMessageAsync](../../aspose.email.clients.graph/igraphclientasync/updatemessageasync/#updatemessageasync_2)(MapiMessage, UpdateSettings, CancellationToken) | Асинхронно обновляет сообщение с необязательными параметрами обновления. |
| [UpdateOverrideAsync](../../aspose.email.clients.graph/igraphclientasync/updateoverrideasync/)(ClassificationOverride, CancellationToken) | Асинхронно обновляет переопределение классификации. |
| [UpdateRuleAsync](../../aspose.email.clients.graph/igraphclientasync/updateruleasync/)(InboxRule, CancellationToken) | Асинхронно обновляет правило входящих. |
| [UpdateTaskAsync](../../aspose.email.clients.graph/igraphclientasync/updatetaskasync/#updatetaskasync_1)(MapiTask, CancellationToken) | Асинхронно обновляет задачу. |
| [UpdateTaskAsync](../../aspose.email.clients.graph/igraphclientasync/updatetaskasync/#updatetaskasync)(MapiTask, UpdateSettings, CancellationToken) | Асинхронно обновляет задачу с необязательными параметрами обновления. |
| [UpdateTaskListAsync](../../aspose.email.clients.graph/igraphclientasync/updatetasklistasync/)(TaskListInfo, CancellationToken) | Асинхронно обновляет список задач. |

### См. также

* interface [IGraphClient](../igraphclient/)
* namespace [Aspose.Email.Clients.Graph](../../aspose.email.clients.graph/)
* assembly [Aspose.Email](../../)


