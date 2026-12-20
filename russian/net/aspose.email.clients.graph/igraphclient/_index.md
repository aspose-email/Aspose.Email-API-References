---
title: "Интерфейс IGraphClient"
second_title: "Aspose.Email для .NET справка по API"
description: "Интерфейс Aspose.Email.Clients.Graph.IGraphClient. Представляет интерфейс клиента Graph REST."
type: docs
weight: 14680
url: /ru/net/aspose.email.clients.graph/igraphclient/
---
## IGraphClient interface

Представляет интерфейс для клиента Graph REST.

```csharp
public interface IGraphClient : IDisposable
```

## Свойства

| Имя | Описание |
| --- | --- |
| [EndPoint](../../aspose.email.clients.graph/igraphclient/endpoint/) { get; set; } | Получает или задает конечную точку Microsoft Graph REST API. Если не указано, по умолчанию используется "https://graph.microsoft.com". |
| [MultipleServicesTokenProvider](../../aspose.email.clients.graph/igraphclient/multipleservicestokenprovider/) { get; set; } | Получает или задает объект, позволяющий получать токен доступа OAuth. |
| [Proxy](../../aspose.email.clients.graph/igraphclient/proxy/) { get; set; } | Получает или задает данные для проксирования доступа к серверу Exchange. |
| [Resource](../../aspose.email.clients.graph/igraphclient/resource/) { get; set; } | Получает или задает тип ресурса. |
| [ResourceId](../../aspose.email.clients.graph/igraphclient/resourceid/) { get; set; } | Получает или задает идентификатор ресурса. Например, для пользователей это может быть имя пользователя (UPN) или идентификатор пользователя. |
| [RetryPolicy](../../aspose.email.clients.graph/igraphclient/retrypolicy/) { get; set; } | Получает или задает политику повторных попыток, используемую для ответов Microsoft Graph с кодами 429 и 503. |
| [TenantId](../../aspose.email.clients.graph/igraphclient/tenantid/) { get; set; } | Получает или задает идентификатор арендатора. |
| [Timeout](../../aspose.email.clients.graph/igraphclient/timeout/) { get; set; } | Получает или задает количество миллисекунд ожидания до истечения времени операции. Значение по умолчанию — 100 000 миллисекунд (100 секунд). |
| [TokenProvider](../../aspose.email.clients.graph/igraphclient/tokenprovider/) { get; set; } | Получает или задает объект, позволяющий получать токен доступа OAuth. |

## Методы

| Имя | Описание |
| --- | --- |
| [CopyFolder](../../aspose.email.clients.graph/igraphclient/copyfolder/)(string, string) | Копировать почтовую папку и её содержимое в другую почтовую папку. |
| [CopyMessage](../../aspose.email.clients.graph/igraphclient/copymessage/)(string, string) | Копировать сообщение в другую почтовую папку. |
| [CopyNotebook](../../aspose.email.clients.graph/igraphclient/copynotebook/)(string, string, string) | Копирует блокнот в папку Notebooks в целевой библиотеке Documents. Папка создаётся, если её не существует. Для операций копирования используется асинхронный шаблон вызова: сначала вызывается действие Copy, затем опрашивается конечная точка операции для получения результата. Разрешения: для вызова этого API требуется одно из следующих разрешений. Делегированные (учётная запись работы или учебы) Notes.Create, Notes.ReadWrite, Notes.ReadWrite.All Делегированные (личная учётная запись Microsoft) Notes.Create, Notes.ReadWrite Приложение Notes.ReadWrite.All |
| [CreateAttachment](../../aspose.email.clients.graph/igraphclient/createattachment/)(string, MapiAttachment) | Создаёт новое вложение для указанного элемента. |
| [CreateCalendarItem](../../aspose.email.clients.graph/igraphclient/createcalendaritem/)(string, MapiCalendar) | Создаёт MapiCalendar в указанном календаре. |
| [CreateCategory](../../aspose.email.clients.graph/igraphclient/createcategory/)(string, CategoryPreset) | Создаёт объект [`OutlookCategory`](../outlookcategory/) в основной списке категорий пользователя. |
| [CreateContact](../../aspose.email.clients.graph/igraphclient/createcontact/)(string, MapiContact) | Создаёт контакт в указанной папке. |
| [CreateFolder](../../aspose.email.clients.graph/igraphclient/createfolder/#createfolder)(string) | Создать новую папку. |
| [CreateFolder](../../aspose.email.clients.graph/igraphclient/createfolder/#createfolder_1)(string, string) | Создать новую папку. |
| [CreateMessage](../../aspose.email.clients.graph/igraphclient/createmessage/#createmessage)(string, MailMessage) | Создаёт сообщение в указанной папке. |
| [CreateMessage](../../aspose.email.clients.graph/igraphclient/createmessage/#createmessage_1)(string, MapiMessage) | Создаёт сообщение в указанной папке. |
| [CreateNotebook](../../aspose.email.clients.graph/igraphclient/createnotebook/)(Notebook) | Создайте новый блокнот OneNote. Разрешения: для вызова этого API требуется одно из следующих разрешений. Делегированные (учетная запись работы или учебы) Notes.Create, Notes.ReadWrite, Notes.ReadWrite.All Делегированные (личная учетная запись Microsoft) Notes.Create, Notes.ReadWrite Приложение Notes.ReadWrite.All |
| [CreateOrUpdateOverride](../../aspose.email.clients.graph/igraphclient/createorupdateoverride/#createorupdateoverride)(ClassificationOverride) | Создайте переопределение для отправителя, идентифицированного SMTP‑адресом. Будущие сообщения с этого SMTP‑адреса будут постоянно классифицироваться согласно указанному переопределению. Примечание: - Если переопределение с тем же SMTP‑адресом уже существует, поля classifyAs и name этого переопределения обновляются предоставленными значениями. - Максимальное количество переопределений, поддерживаемых для почтового ящика, составляет 1000, основываясь на уникальных SMTP‑адресах отправителей. Разрешения: Делегированные (учетная запись работы или учебы) Mail.ReadWrite Делегированные (личная учетная запись Microsoft) Mail.ReadWrite Приложение Mail.ReadWrite |
| [CreateOrUpdateOverride](../../aspose.email.clients.graph/igraphclient/createorupdateoverride/#createorupdateoverride_1)(MailAddress, ClassificationType) | Создайте переопределение для отправителя, идентифицированного SMTP‑адресом. Будущие сообщения с этого SMTP‑адреса будут постоянно классифицироваться согласно указанному переопределению. Примечание: - Если переопределение с тем же SMTP‑адресом уже существует, поля classifyAs и name этого переопределения обновляются предоставленными значениями. - Максимальное количество переопределений, поддерживаемых для почтового ящика, составляет 1000, основываясь на уникальных SMTP‑адресах отправителей. Разрешения: Делегированные (учетная запись работы или учебы) Mail.ReadWrite Делегированные (личная учетная запись Microsoft) Mail.ReadWrite Приложение Mail.ReadWrite |
| [CreateRule](../../aspose.email.clients.graph/igraphclient/createrule/)(InboxRule) | Создайте правило сообщения, указав набор условий и действий. Outlook выполняет эти действия, если входящее сообщение во Входящих пользователя соответствует указанным условиям. Разрешения: для вызова этого API требуется одно из следующих разрешений. Чтобы узнать больше, включая выбор разрешений, см. Разрешения. Делегированные (учетная запись работы или учебы) MailboxSettings.ReadWrite Делегированные (личная учетная запись Microsoft) MailboxSettings.ReadWrite Приложение MailboxSettings.ReadWrite |
| [CreateTask](../../aspose.email.clients.graph/igraphclient/createtask/)(MapiTask, string) | Создает задачу в указанной папке |
| [CreateTaskList](../../aspose.email.clients.graph/igraphclient/createtasklist/)(TaskListInfo) | Создает новый список задач. |
| [Delete](../../aspose.email.clients.graph/igraphclient/delete/)(string) | Удалить объект. |
| [DeleteAttachment](../../aspose.email.clients.graph/igraphclient/deleteattachment/)(string) | Удаляет вложение |
| [DeleteTaskList](../../aspose.email.clients.graph/igraphclient/deletetasklist/)(string) | Удалить список задач. |
| [FetchAttachment](../../aspose.email.clients.graph/igraphclient/fetchattachment/)(string) | Получает вложение по указанному идентификатору |
| [FetchCalendarItem](../../aspose.email.clients.graph/igraphclient/fetchcalendaritem/)(string) | Получает MapiCalendar по указанному идентификатору |
| [FetchCategory](../../aspose.email.clients.graph/igraphclient/fetchcategory/)(string) | Получить свойства и взаимосвязи указанного объекта outlookCategory. |
| [FetchContact](../../aspose.email.clients.graph/igraphclient/fetchcontact/)(string) | Получает MapiContact по указанному идентификатору |
| [FetchMessage](../../aspose.email.clients.graph/igraphclient/fetchmessage/)(string) | Получает сообщение по указанному идентификатору |
| [FetchNotebook](../../aspose.email.clients.graph/igraphclient/fetchnotebook/)(string) | Получить свойства и взаимосвязи объекта блокнота. Разрешения: для вызова этого API требуется одно из следующих разрешений. Делегированные (учетная запись работы или учебы) Notes.Create, Notes.Read, Notes.ReadWrite, Notes.Read.All, Notes.ReadWrite.All Делегированные (личная учетная запись Microsoft) Notes.Create, Notes.Read, Notes.ReadWrite Приложение Notes.Read.All, Notes.ReadWrite.All |
| [FetchRule](../../aspose.email.clients.graph/igraphclient/fetchrule/)(string) | Получить свойства и взаимосвязи объекта правила сообщения. Разрешения: для вызова этого API требуется одно из следующих разрешений. Чтобы узнать больше, включая выбор разрешений, см. Разрешения. Делегированные (учетная запись работы или учебы) MailboxSettings.Read Делегированные (личная учетная запись Microsoft) MailboxSettings.Read Приложение MailboxSettings.Read |
| [FetchTask](../../aspose.email.clients.graph/igraphclient/fetchtask/)(string) | Получает MapiTask по указанному идентификатору |
| [GetContactFolder](../../aspose.email.clients.graph/igraphclient/getcontactfolder/)() | Получает основную папку контактов. Этот метод требует наличия хотя бы одного контакта в основной папке контактов, иначе вернёт null. https://learn.microsoft.com/en-us/answers/questions/854621/how-to-get-folder-id-of-default-contacts-folder-wh |
| [GetFolder](../../aspose.email.clients.graph/igraphclient/getfolder/)(string) | Получает папку по идентификатору. |
| [GetOneNoteOperationStatus](../../aspose.email.clients.graph/igraphclient/getonenoteoperationstatus/)(string) | Получить статус длительной операции OneNote. Это относится к операциям, которые возвращают заголовок Operation-Location в ответе, таким как CopyNotebook, CopyToNotebook, CopyToSectionGroup и CopyToSection. Вы можете опрашивать конечную точку Operation-Location, пока свойство status не вернёт значение completed или failed. Если статус completed, свойство resourceLocation содержит URI конечной точки ресурса. Если статус failed, свойства error и @api.diagnostics предоставляют информацию об ошибке. |
| [GetTaskList](../../aspose.email.clients.graph/igraphclient/gettasklist/)(string) | Получает список задач по идентификатору. |
| [ListAttachments](../../aspose.email.clients.graph/igraphclient/listattachments/)(string, ODataQueryBuilder) | Список вложений из исходного сообщения. |
| [ListCalendarItems](../../aspose.email.clients.graph/igraphclient/listcalendaritems/)(string, ODataQueryBuilder) | Список MapiCalendar из календаря. |
| [ListCalendars](../../aspose.email.clients.graph/igraphclient/listcalendars/)(ODataQueryBuilder) | Список элементов CalendarInfo. |
| [ListCategories](../../aspose.email.clients.graph/igraphclient/listcategories/)(ODataQueryBuilder) | Получить все категории, определённые для пользователя. |
| [ListContactFolders](../../aspose.email.clients.graph/igraphclient/listcontactfolders/)(ODataQueryBuilder) | Получить коллекцию дочерних папок в корневой папке контактов. |
| [ListContacts](../../aspose.email.clients.graph/igraphclient/listcontacts/)(string, ODataQueryBuilder) | Вывести список MapiContact из родительской папки. |
| [ListFolders](../../aspose.email.clients.graph/igraphclient/listfolders/#listfolders)(ODataQueryBuilder) | Вывести список папок из родительской папки для папок, отображаемых в обычных почтовых клиентах, таких как входящие. |
| [ListFolders](../../aspose.email.clients.graph/igraphclient/listfolders/#listfolders_1)(string, ODataQueryBuilder) | Вывести список папок из родительской папки для папок, отображаемых в обычных почтовых клиентах, таких как входящие. |
| [ListMessages](../../aspose.email.clients.graph/igraphclient/listmessages/#listmessages_1)(string, ODataQueryBuilder) | Вывести список MessageInfo из родительской папки. |
| [ListMessages](../../aspose.email.clients.graph/igraphclient/listmessages/#listmessages)(string, PageInfo, MailQuery) | Вывести список MessageInfo из родительской папки. |
| [ListNotebooks](../../aspose.email.clients.graph/igraphclient/listnotebooks/)(ODataQueryBuilder) | Получить список объектов блокнота. Разрешения: для вызова этого API требуется одно из следующих разрешений. Делегированные (учетная запись работы или учебы) Notes.Create, Notes.Read, Notes.ReadWrite, Notes.Read.All, Notes.ReadWrite.All Делегированные (личная учетная запись Microsoft) Notes.Create, Notes.Read, Notes.ReadWrite Приложение Notes.Read.All, Notes.ReadWrite.All |
| [ListOverrides](../../aspose.email.clients.graph/igraphclient/listoverrides/)(ODataQueryBuilder) | Получить переопределения, которые пользователь настроил для постоянной классификации сообщений от определённых отправителей определённым образом. Каждое переопределение соответствует SMTP‑адресу отправителя. Изначально у пользователя нет переопределений. Разрешения: для вызова этого API требуется одно из следующих разрешений. Подробнее, включая выбор разрешений, см. Разрешения. Делегированные (учетная запись работы или учебы) Mail.Read Делегированные (личная учетная запись Microsoft) Mail.Read Приложение Mail.Read |
| [ListRules](../../aspose.email.clients.graph/igraphclient/listrules/)(ODataQueryBuilder) | Получить все объекты messageRule, определённые для входящих пользователя. Разрешения: для вызова этого API требуется одно из следующих разрешений. Подробнее, включая выбор разрешений, см. Разрешения. Делегированные (учетная запись работы или учебы) MailboxSettings.Read Делегированные (личная учетная запись Microsoft) MailboxSettings.Read Приложение MailboxSettings.Read |
| [ListTaskLists](../../aspose.email.clients.graph/igraphclient/listtasklists/)(ODataQueryBuilder) | Вывести список элементов TaskList. |
| [ListTasks](../../aspose.email.clients.graph/igraphclient/listtasks/)(string, ODataQueryBuilder) | Вывести список MapiTask из родительского TaskList. |
| [MoveFolder](../../aspose.email.clients.graph/igraphclient/movefolder/)(string, string) | Переместить почтовую папку и её содержимое в другую почтовую папку. |
| [MoveMessage](../../aspose.email.clients.graph/igraphclient/movemessage/)(string, string) | Переместить сообщение в другую почтовую папку. |
| [Send](../../aspose.email.clients.graph/igraphclient/send/#send)(MailMessage) | Отправляет электронное сообщение |
| [Send](../../aspose.email.clients.graph/igraphclient/send/#send_1)(MapiMessage) | Отправляет электронное сообщение |
| [Send](../../aspose.email.clients.graph/igraphclient/send/#send_3)(string) | Отправить сообщение из папки черновиков. Черновик сообщения может быть новым черновиком, черновиком ответа, черновиком ответа всем или черновиком пересылки. Затем сообщение сохраняется в папке Отправленные. |
| [Send](../../aspose.email.clients.graph/igraphclient/send/#send_2)(MapiMessage, bool) | Отправляет электронное сообщение |
| [SendAsMime](../../aspose.email.clients.graph/igraphclient/sendasmime/)(MapiMessage) | Отправляет электронное сообщение в формате MIME |
| [SetRead](../../aspose.email.clients.graph/igraphclient/setread/)(string) | Пометить сообщение как прочитанное |
| [UpdateCalendarItem](../../aspose.email.clients.graph/igraphclient/updatecalendaritem/#updatecalendaritem)(MapiCalendar) | Обновляет MapiCalendar |
| [UpdateCalendarItem](../../aspose.email.clients.graph/igraphclient/updatecalendaritem/#updatecalendaritem_1)(MapiCalendar, UpdateSettings) | Обновляет встречу |
| [UpdateCategory](../../aspose.email.clients.graph/igraphclient/updatecategory/)(OutlookCategory) | Обновляет предустановленную константу цвета для указанной категории |
| [UpdateContact](../../aspose.email.clients.graph/igraphclient/updatecontact/)(MapiContact) | Обновляет контакт |
| [UpdateFolder](../../aspose.email.clients.graph/igraphclient/updatefolder/)(FolderInfo) | Обновляет папку. |
| [UpdateMessage](../../aspose.email.clients.graph/igraphclient/updatemessage/#updatemessage)(MailMessage) | Обновляет сообщение |
| [UpdateMessage](../../aspose.email.clients.graph/igraphclient/updatemessage/#updatemessage_2)(MapiMessage) | Обновляет сообщение |
| [UpdateMessage](../../aspose.email.clients.graph/igraphclient/updatemessage/#updatemessage_1)(MailMessage, UpdateSettings) | Обновляет сообщение |
| [UpdateMessage](../../aspose.email.clients.graph/igraphclient/updatemessage/#updatemessage_3)(MapiMessage, UpdateSettings) | Обновляет сообщение |
| [UpdateOverride](../../aspose.email.clients.graph/igraphclient/updateoverride/)(ClassificationOverride) | Изменить поле classifyAs переопределения согласно указаниям. Этот метод нельзя использовать для изменения каких‑либо других полей экземпляра ClassificationOverride. Если переопределение существует для отправителя и отправитель изменяет своё отображаемое имя, можно использовать CreateOrUpdateOverride, чтобы принудительно обновить поле name в существующем переопределении. Если переопределение существует для отправителя и отправитель изменяет свой SMTP‑адрес, единственный способ «обновить» переопределение для этого отправителя — удалить существующее переопределение и создать новое с новым SMTP‑адресом. Разрешения: для вызова этого API требуется одно из следующих разрешений. Подробнее, включая выбор разрешений, см. Разрешения. Делегированные (учетная запись работы или учебы) Mail.ReadWrite Делегированные (личная учетная запись Microsoft) Mail.ReadWrite Приложение Mail.ReadWrite |
| [UpdateRule](../../aspose.email.clients.graph/igraphclient/updaterule/)(InboxRule) | Изменить записываемые свойства объекта messageRule и сохранить изменения. Разрешения: для вызова этого API требуется одно из следующих разрешений. Подробнее, включая выбор разрешений, см. Разрешения. Делегированные (учетная запись работы или учебы) MailboxSettings.ReadWrite Делегированные (личная учетная запись Microsoft) MailboxSettings.ReadWrite Приложение MailboxSettings.ReadWrite |
| [UpdateTask](../../aspose.email.clients.graph/igraphclient/updatetask/#updatetask)(MapiTask) | Обновляет задачу |
| [UpdateTask](../../aspose.email.clients.graph/igraphclient/updatetask/#updatetask_1)(MapiTask, UpdateSettings) | Обновляет задачу |
| [UpdateTaskList](../../aspose.email.clients.graph/igraphclient/updatetasklist/)(TaskListInfo) | Обновляет TaskList. |

### См. также

* namespace [Aspose.Email.Clients.Graph](../../aspose.email.clients.graph/)
* assembly [Aspose.Email](../../)


