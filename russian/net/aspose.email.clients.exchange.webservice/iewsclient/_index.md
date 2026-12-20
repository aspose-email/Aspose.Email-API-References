---
title: "Интерфейс IEWSClient"
second_title: "Aspose.Email для .NET справка по API"
description: "Интерфейс Aspose.Email.Clients.Exchange.WebService.IEWSClient. Представляет интерфейс клиента Exchange"
type: docs
weight: 2560
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/
---
## IEWSClient interface

Представляет интерфейс для клиента Exchange.

```csharp
public interface IEWSClient : IExchangeClientBase
```

## Свойства

| Имя | Описание |
| --- | --- |
| [CalendarFolderEventFilter](../../aspose.email.clients.exchange.webservice/iewsclient/calendarfoldereventfilter/) { get; set; } | Указывает типы событий для папки Calendar |
| [ContactsFolderEventFilter](../../aspose.email.clients.exchange.webservice/iewsclient/contactsfoldereventfilter/) { get; set; } | Указывает типы событий для папки Contacts |
| [CurrentCalendarFolderUri](../../aspose.email.clients.exchange.webservice/iewsclient/currentcalendarfolderuri/) { get; set; } | Получает или задает текущий URI папки календаря |
| [DeletedItemsFolderEventFilter](../../aspose.email.clients.exchange.webservice/iewsclient/deleteditemsfoldereventfilter/) { get; set; } | Указывает типы событий для папки DeletedItems |
| [DraftsFolderEventFilter](../../aspose.email.clients.exchange.webservice/iewsclient/draftsfoldereventfilter/) { get; set; } | Указывает типы событий для папки Drafts |
| [EnableDecompression](../../aspose.email.clients.exchange.webservice/iewsclient/enabledecompression/) { get; set; } | Получает или задает значение, указывающее, включено ли распаковывание |
| [Headers](../../aspose.email.clients.exchange.webservice/iewsclient/headers/) { get; } | Получает массив пар имя‑значение, которые добавляются в WebHeaderCollection в запросе EWS. |
| [InboxFolderEventFilter](../../aspose.email.clients.exchange.webservice/iewsclient/inboxfoldereventfilter/) { get; set; } | Указывает типы событий для папки Inbox |
| [JournalFolderEventFilter](../../aspose.email.clients.exchange.webservice/iewsclient/journalfoldereventfilter/) { get; set; } | Указывает типы событий для папки Journal |
| [MailboxInfo](../../aspose.email.clients.exchange.webservice/iewsclient/mailboxinfo/) { get; } | Получает информацию о почтовом ящике. |
| [NotesFolderEventFilter](../../aspose.email.clients.exchange.webservice/iewsclient/notesfoldereventfilter/) { get; set; } | Указывает типы событий для папки Notes |
| [NotificationsCheckInterval](../../aspose.email.clients.exchange.webservice/iewsclient/notificationscheckinterval/) { get; set; } | Определяет интервал проверки уведомлений |
| [NotificationTimeout](../../aspose.email.clients.exchange.webservice/iewsclient/notificationtimeout/) { get; set; } | Определяет тайм‑аут для серверных уведомлений |
| [OutboxFolderEventFilter](../../aspose.email.clients.exchange.webservice/iewsclient/outboxfoldereventfilter/) { get; set; } | Указывает типы событий для папки Outbox |
| [ReconnectCount](../../aspose.email.clients.exchange.webservice/iewsclient/reconnectcount/) { get; set; } | Получает или задает количество попыток переподключения при разрывах соединения. |
| [ReturnClientRequestId](../../aspose.email.clients.exchange.webservice/iewsclient/returnclientrequestid/) { get; set; } | Получает или задает флаг, указывающий, требуется ли клиенту, чтобы сервер возвращал идентификатор запроса. |
| [RootFolderEventFilter](../../aspose.email.clients.exchange.webservice/iewsclient/rootfoldereventfilter/) { get; set; } | Указывает типы событий для корневой папки |
| [SentItemsFolderEventFilter](../../aspose.email.clients.exchange.webservice/iewsclient/sentitemsfoldereventfilter/) { get; set; } | Указывает типы событий для папки SentItems |
| [ServerVersion](../../aspose.email.clients.exchange.webservice/iewsclient/serverversion/) { get; } | Получает информацию о текущей версии MS Exchange. |
| [TasksFolderEventFilter](../../aspose.email.clients.exchange.webservice/iewsclient/tasksfoldereventfilter/) { get; set; } | Указывает типы событий для папки Tasks |
| [TimezoneId](../../aspose.email.clients.exchange.webservice/iewsclient/timezoneid/) { get; set; } | Получает или задает идентификатор часового пояса |
| [UseSlashAsFolderSeparator](../../aspose.email.clients.exchange.webservice/iewsclient/useslashasfolderseparator/) { get; set; } | Получает или задает значение, определяющее, используется ли символ '/' в качестве разделителя папок. |

## Методы

| Имя | Описание |
| --- | --- |
| [AddHeader](../../aspose.email.clients.exchange.webservice/iewsclient/addheader/)(string, string) | Добавляет имя и значение в WebHeaderCollection в запросе EWS. |
| [AddToDistributionList](../../aspose.email.clients.exchange.webservice/iewsclient/addtodistributionlist/)(ExchangeDistributionList, MailAddressCollection) | Добавляет участников в список рассылки. |
| [AppendMessage](../../aspose.email.clients.exchange.webservice/iewsclient/appendmessage/#appendmessage)(MailMessage) | Загружает сообщение электронной почты в папку Inbox |
| [AppendMessage](../../aspose.email.clients.exchange.webservice/iewsclient/appendmessage/#appendmessage_1)(MapiMessage) | Загружает почтовое сообщение в указанную папку |
| [AppendMessage](../../aspose.email.clients.exchange.webservice/iewsclient/appendmessage/#appendmessage_2)(MapiMessage, bool) | Загружает почтовое сообщение в указанную папку |
| [AppendMessage](../../aspose.email.clients.exchange.webservice/iewsclient/appendmessage/#appendmessage_3)(string, MailMessage) | Загружает почтовое сообщение в указанную папку |
| [AppendMessage](../../aspose.email.clients.exchange.webservice/iewsclient/appendmessage/#appendmessage_4)(string, MapiMessage, bool) | Загружает почтовое сообщение в указанную папку |
| [AppendMessages](../../aspose.email.clients.exchange.webservice/iewsclient/appendmessages/#appendmessages_1)(IEnumerable&lt;MailMessage&gt;) | Загружает почтовое сообщение в указанную папку |
| [AppendMessages](../../aspose.email.clients.exchange.webservice/iewsclient/appendmessages/#appendmessages)(params MailMessage[]) | Загружает почтовое сообщение в указанную папку |
| [AppendMessages](../../aspose.email.clients.exchange.webservice/iewsclient/appendmessages/#appendmessages_3)(string, IEnumerable&lt;MailMessage&gt;) | Загружает сообщения электронной почты в указанную папку |
| [AppendMessages](../../aspose.email.clients.exchange.webservice/iewsclient/appendmessages/#appendmessages_4)(string, IEnumerable&lt;MapiMessage&gt;) | Загружает сообщения MAPI в указанную папку |
| [AppendMessages](../../aspose.email.clients.exchange.webservice/iewsclient/appendmessages/#appendmessages_2)(string, params MailMessage[]) | Загружает почтовое сообщение в указанную папку |
| [ArchiveItem](../../aspose.email.clients.exchange.webservice/iewsclient/archiveitem/#archiveitem)(string, Appointment) | Операция ArchiveItem перемещает элемент в архивный почтовый ящик пользователя. |
| [ArchiveItem](../../aspose.email.clients.exchange.webservice/iewsclient/archiveitem/#archiveitem_1)(string, ExchangeTask) | Операция ArchiveItem перемещает элемент в архивный почтовый ящик пользователя. |
| [ArchiveItem](../../aspose.email.clients.exchange.webservice/iewsclient/archiveitem/#archiveitem_2)(string, MapiMessageItemBase) | Операция ArchiveItem перемещает элемент в архивный почтовый ящик пользователя. |
| [ArchiveItem](../../aspose.email.clients.exchange.webservice/iewsclient/archiveitem/#archiveitem_3)(string, string) | Операция ArchiveItem перемещает элемент в архивный почтовый ящик пользователя. |
| [Backup](../../aspose.email.clients.exchange.webservice/iewsclient/backup/#backup)(ExchangeFolderInfoCollection, Stream, BackupOptions) | Создаёт резервные копии содержимого указанных папок |
| [Backup](../../aspose.email.clients.exchange.webservice/iewsclient/backup/#backup_1)(ExchangeFolderInfoCollection, string, BackupOptions) | Создаёт резервные копии содержимого указанных папок |
| [CancelAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/cancelappointment/#cancelappointment)(Appointment) | Отменяет встречу. |
| [CancelAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/cancelappointment/#cancelappointment_2)(MapiCalendar) | Отменяет встречу. |
| [CancelAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/cancelappointment/#cancelappointment_4)(string) | Отменяет существующее собрание в календаре организатора |
| [CancelAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/cancelappointment/#cancelappointment_1)(Appointment, string) | Отменяет встречу. |
| [CancelAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/cancelappointment/#cancelappointment_3)(MapiCalendar, string) | Отменяет встречу. |
| [CancelAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/cancelappointment/#cancelappointment_5)(string, string) | Отменяет существующее собрание в календаре организатора |
| [CheckUserAvailability](../../aspose.email.clients.exchange.webservice/iewsclient/checkuseravailability/#checkuseravailability)(string, DateRange) | Проверяет доступность пользователя в указанном временном интервале. |
| [CheckUserAvailability](../../aspose.email.clients.exchange.webservice/iewsclient/checkuseravailability/#checkuseravailability_1)(StringCollection, DateRange) | Проверяет доступность пользователей в указанном временном интервале. |
| [CloseAccess](../../aspose.email.clients.exchange.webservice/iewsclient/closeaccess/#closeaccess_1)(ExchangeDelegateUser, string) | Закрывает доступ к указанному почтовому ящику для указанного пользователя. |
| [CloseAccess](../../aspose.email.clients.exchange.webservice/iewsclient/closeaccess/#closeaccess_2)(ExchangeDelegateUserCollection, string) | Закрывает доступ к указанному почтовому ящику для указанного пользователя. |
| [CloseAccess](../../aspose.email.clients.exchange.webservice/iewsclient/closeaccess/#closeaccess)(ExchangeFolderUserInfo, string) | Закрывает доступ к указанному почтовому ящику для указанного пользователя. |
| [CloseAccess](../../aspose.email.clients.exchange.webservice/iewsclient/closeaccess/#closeaccess_3)(string, string) | Закрывает доступ к указанному почтовому ящику для указанного пользователя. |
| [CopyConversationItems](../../aspose.email.clients.exchange.webservice/iewsclient/copyconversationitems/#copyconversationitems)(string, string) | Копирует элементы беседы в указанную целевую папку |
| [CopyConversationItems](../../aspose.email.clients.exchange.webservice/iewsclient/copyconversationitems/#copyconversationitems_1)(string, string, string) | Копирует элементы беседы, находящиеся в указанной папке, в указанную целевую папку |
| [CopyItem](../../aspose.email.clients.exchange.webservice/iewsclient/copyitem/)(string, string) | Копирует элемент в указанную папку |
| [CreateAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/createappointment/#createappointment)(Appointment) | Создает встречу. |
| [CreateAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/createappointment/#createappointment_1)(Appointment, string) | Создает встречу. |
| [CreateAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/createappointment/#createappointment_2)(MapiCalendar, string, bool) | Создает встречу. |
| [CreateCalendarSharingInvitationMessage](../../aspose.email.clients.exchange.webservice/iewsclient/createcalendarsharinginvitationmessage/)(string) | Создает сообщение‑приглашение на совместное использование календаря. |
| [CreateContact](../../aspose.email.clients.exchange.webservice/iewsclient/createcontact/#createcontact)(Contact) | Создает элемент контакта в хранилище Exchange. |
| [CreateContact](../../aspose.email.clients.exchange.webservice/iewsclient/createcontact/#createcontact_1)(string, Contact) | Создает элемент контакта в указанной папке. |
| [CreateDistributionList](../../aspose.email.clients.exchange.webservice/iewsclient/createdistributionlist/)(ExchangeDistributionList, MailAddressCollection) | Создает приватный список рассылки. |
| [CreateFolder](../../aspose.email.clients.exchange.webservice/iewsclient/createfolder/#createfolder)(string) | Создает новую папку в корневой папке. |
| [CreateFolder](../../aspose.email.clients.exchange.webservice/iewsclient/createfolder/#createfolder_1)(string, ExchangeFolderType) | Создает новую папку в корневой папке. |
| [CreateFolder](../../aspose.email.clients.exchange.webservice/iewsclient/createfolder/#createfolder_2)(string, string) | Создает новую папку с указанным именем в указанной родительской папке. |
| [CreateFolder](../../aspose.email.clients.exchange.webservice/iewsclient/createfolder/#createfolder_3)(string, string, ExchangeFolderPermissionCollection) | Создает новую папку |
| [CreateFolder](../../aspose.email.clients.exchange.webservice/iewsclient/createfolder/#createfolder_5)(string, string, ExchangeFolderType) | Создает новую папку |
| [CreateFolder](../../aspose.email.clients.exchange.webservice/iewsclient/createfolder/#createfolder_4)(string, string, ExchangeFolderPermissionCollection, string) | Создает новую папку |
| [CreateInboxRule](../../aspose.email.clients.exchange.webservice/iewsclient/createinboxrule/#createinboxrule)(InboxRule) | Создает указанное правило входящих |
| [CreateInboxRule](../../aspose.email.clients.exchange.webservice/iewsclient/createinboxrule/#createinboxrule_1)(InboxRule, string) | Создает указанное правило входящих |
| [CreateItem](../../aspose.email.clients.exchange.webservice/iewsclient/createitem/#createitem)(MapiMessageItemBase) | Создает указанный элемент в папке элементов по умолчанию. |
| [CreateItem](../../aspose.email.clients.exchange.webservice/iewsclient/createitem/#createitem_1)(string, MapiMessageItemBase) | Создает указанный элемент в указанной папке. |
| [CreateItems](../../aspose.email.clients.exchange.webservice/iewsclient/createitems/)(ExchangeStreamedItem[], string) | Создает указанные элементы в указанной папке |
| [CreatePublicFolder](../../aspose.email.clients.exchange.webservice/iewsclient/createpublicfolder/#createpublicfolder)(string, ExchangeFolderPermissionCollection) | Создает указанную общедоступную папку в корневой общедоступной папке |
| [CreatePublicFolder](../../aspose.email.clients.exchange.webservice/iewsclient/createpublicfolder/#createpublicfolder_1)(string, ExchangeFolderPermissionCollection, ExchangeFolderType) | Создает указанную общедоступную папку в корневой общедоступной папке |
| [CreatePublicFolder](../../aspose.email.clients.exchange.webservice/iewsclient/createpublicfolder/#createpublicfolder_2)(string, string, ExchangeFolderPermissionCollection) | Создает указанную общедоступную папку в корневой общедоступной папке |
| [CreateTask](../../aspose.email.clients.exchange.webservice/iewsclient/createtask/#createtask)(ExchangeTask) | Создает указанную задачу в папке задач по умолчанию. |
| [CreateTask](../../aspose.email.clients.exchange.webservice/iewsclient/createtask/#createtask_1)(string, ExchangeTask) | Создает указанную задачу в указанной папке. |
| [CreateUserConfiguration](../../aspose.email.clients.exchange.webservice/iewsclient/createuserconfiguration/)(UserConfiguration) | Создает указанную пользовательскую конфигурацию |
| [DelegateAccess](../../aspose.email.clients.exchange.webservice/iewsclient/delegateaccess/#delegateaccess)(ExchangeDelegateUser, string) | Предоставляет доступ к указанному почтовому ящику указанному пользователю. |
| [DelegateAccess](../../aspose.email.clients.exchange.webservice/iewsclient/delegateaccess/#delegateaccess_1)(ExchangeDelegateUserCollection, string) | Предоставляет доступ к почтовому ящику указанным пользователям. |
| [DelegateAccess](../../aspose.email.clients.exchange.webservice/iewsclient/delegateaccess/#delegateaccess_2)(string, ExchangeDelegateFolderPermissionLevel, string) | Предоставляет доступ к основному почтовому ящику указанному пользователю. |
| [DeleteConversationItems](../../aspose.email.clients.exchange.webservice/iewsclient/deleteconversationitems/#deleteconversationitems)(string) | Удаляет все элементы указанного разговора |
| [DeleteConversationItems](../../aspose.email.clients.exchange.webservice/iewsclient/deleteconversationitems/#deleteconversationitems_1)(string, string) | Удаляет элементы разговора, которые находятся в указанной папке |
| [DeleteDistributionList](../../aspose.email.clients.exchange.webservice/iewsclient/deletedistributionlist/)(ExchangeDistributionList, bool) | Удаляет список рассылки. |
| [DeleteFolder](../../aspose.email.clients.exchange.webservice/iewsclient/deletefolder/#deletefolder)(string) | Удаляет папку |
| [DeleteFolder](../../aspose.email.clients.exchange.webservice/iewsclient/deletefolder/#deletefolder_1)(string, bool) | Удаляет папку |
| [DeleteFolders](../../aspose.email.clients.exchange.webservice/iewsclient/deletefolders/#deletefolders)(ExchangeFolderInfoCollection) | Удаляет указанные папки |
| [DeleteFolders](../../aspose.email.clients.exchange.webservice/iewsclient/deletefolders/#deletefolders_2)(StringCollection) | Удаляет указанные папки |
| [DeleteFolders](../../aspose.email.clients.exchange.webservice/iewsclient/deletefolders/#deletefolders_1)(ExchangeFolderInfoCollection, bool) | Удаляет указанные папки |
| [DeleteFolders](../../aspose.email.clients.exchange.webservice/iewsclient/deletefolders/#deletefolders_3)(StringCollection, bool) | Удаляет папку |
| [DeleteFromDistributionList](../../aspose.email.clients.exchange.webservice/iewsclient/deletefromdistributionlist/)(ExchangeDistributionList, MailAddressCollection) | Удаляет участников из списка рассылки. |
| [DeleteInboxRule](../../aspose.email.clients.exchange.webservice/iewsclient/deleteinboxrule/#deleteinboxrule)(string) | Удаляет указанное правило входящих |
| [DeleteInboxRule](../../aspose.email.clients.exchange.webservice/iewsclient/deleteinboxrule/#deleteinboxrule_1)(string, string) | Удаляет указанное правило входящих |
| [DeleteItem](../../aspose.email.clients.exchange.webservice/iewsclient/deleteitem/)(string, DeletionOptions) | Удаляет указанный элемент |
| [DeleteItems](../../aspose.email.clients.exchange.webservice/iewsclient/deleteitems/)(IEnumerable&lt;string&gt;, DeletionOptions) | Удаляет указанные элементы |
| [DeleteUserConfiguration](../../aspose.email.clients.exchange.webservice/iewsclient/deleteuserconfiguration/)(UserConfigurationName) | Удаляет указанную пользовательскую конфигурацию |
| [DisconnectPhoneCall](../../aspose.email.clients.exchange.webservice/iewsclient/disconnectphonecall/)(string) | Разрывает телефонный звонок, указанный по идентификатору. |
| [EmptyFolder](../../aspose.email.clients.exchange.webservice/iewsclient/emptyfolder/#emptyfolder)(string) | Очищает указанную папку. Подпапки не будут удалены; удалённые элементы будут перемещены в папку DeletedItems |
| [EmptyFolder](../../aspose.email.clients.exchange.webservice/iewsclient/emptyfolder/#emptyfolder_1)(string, EmptyFolderOptions) | Очищает указанную папку |
| [ExpandDistributionList](../../aspose.email.clients.exchange.webservice/iewsclient/expanddistributionlist/)(MailAddress) | Разворачивает участников публичного списка рассылки. |
| [ExportItems](../../aspose.email.clients.exchange.webservice/iewsclient/exportitems/)(params string[]) | Экспортирует указанные элементы из почтового ящика |
| [FetchAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/fetchappointment/#fetchappointment)(string) | Получить указанную встречу с сервера. |
| [FetchAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/fetchappointment/#fetchappointment_1)(string, string) | Получить указанную встречу с сервера. |
| [FetchAttachment](../../aspose.email.clients.exchange.webservice/iewsclient/fetchattachment/)(string) | Получает вложение |
| [FetchConversationMessages](../../aspose.email.clients.exchange.webservice/iewsclient/fetchconversationmessages/)(string) | Получает указанные сообщения беседы |
| [FetchDistributionList](../../aspose.email.clients.exchange.webservice/iewsclient/fetchdistributionlist/)(ExchangeDistributionList) | Получает участников приватного списка рассылки. |
| [FetchItem](../../aspose.email.clients.exchange.webservice/iewsclient/fetchitem/#fetchitem)(string) | Получает элемент как [`MapiMessage`](../../aspose.email.mapi/mapimessage/). |
| [FetchItem](../../aspose.email.clients.exchange.webservice/iewsclient/fetchitem/#fetchitem_1)(string, IEnumerable&lt;PropertyDescriptor&gt;) | Получает элемент как [`MapiMessage`](../../aspose.email.mapi/mapimessage/). |
| [FetchItems](../../aspose.email.clients.exchange.webservice/iewsclient/fetchitems/)(EwsFetchItems) | Получает элементы. |
| [FetchMapiCalendar](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmapicalendar/#fetchmapicalendar)(IEnumerable&lt;string&gt;) | Получить массив объектов [`MapiCalendar`](../../aspose.email.mapi/mapicalendar/). |
| [FetchMapiCalendar](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmapicalendar/#fetchmapicalendar_1)(IEnumerable&lt;string&gt;, IEnumerable&lt;PropertyDescriptor&gt;) | Получить массив объектов [`MapiCalendar`](../../aspose.email.mapi/mapicalendar/). |
| [FetchMapiMessages](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmapimessages/#fetchmapimessages)(IEnumerable&lt;string&gt;) | Получает указанные сообщения |
| [FetchMapiMessages](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmapimessages/#fetchmapimessages_1)(IEnumerable&lt;string&gt;, IEnumerable&lt;PropertyDescriptor&gt;) | Получает указанные сообщения |
| [FetchMapiNotes](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmapinotes/#fetchmapinotes)(IEnumerable&lt;string&gt;) | Получить массив объектов [`MapiNote`](../../aspose.email.mapi/mapinote/). |
| [FetchMapiNotes](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmapinotes/#fetchmapinotes_1)(IEnumerable&lt;string&gt;, IEnumerable&lt;PropertyDescriptor&gt;) | Получить массив объектов [`MapiNote`](../../aspose.email.mapi/mapinote/). |
| [FetchMapiTasks](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmapitasks/#fetchmapitasks)(IEnumerable&lt;string&gt;) | Получить массив объектов [`MapiTask`](../../aspose.email.mapi/mapitask/). |
| [FetchMapiTasks](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmapitasks/#fetchmapitasks_1)(IEnumerable&lt;string&gt;, IEnumerable&lt;PropertyDescriptor&gt;) | Получить массив объектов [`MapiTask`](../../aspose.email.mapi/mapitask/). |
| [FetchMessage](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmessage/#fetchmessage)(string) | Получает сообщение. |
| [FetchMessage](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmessage/#fetchmessage_1)(string, IEnumerable&lt;PropertyDescriptor&gt;) | Получает сообщение с сервера |
| [FetchMessages](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmessages/#fetchmessages)(IEnumerable&lt;ExchangeMessageInfo&gt;) | Получает указанные сообщения |
| [FetchMessages](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmessages/#fetchmessages_1)(IEnumerable&lt;string&gt;) | Получает указанные сообщения |
| [FetchMessages](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmessages/#fetchmessages_3)(StringCollection) | Получает указанные сообщения |
| [FetchMessages](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmessages/#fetchmessages_2)(IEnumerable&lt;string&gt;, IEnumerable&lt;PropertyDescriptor&gt;) | Получает указанные сообщения |
| [FetchTask](../../aspose.email.clients.exchange.webservice/iewsclient/fetchtask/)(string) | Получает указанную задачу. |
| [FindConversations](../../aspose.email.clients.exchange.webservice/iewsclient/findconversations/)(string) | Находит беседы в указанной папке |
| [FindMessageTrackingReport](../../aspose.email.clients.exchange.webservice/iewsclient/findmessagetrackingreport/)(FindMessageTrackingReportOptions) | Находит сообщения, соответствующие указанным критериям. |
| [FindPeople](../../aspose.email.clients.exchange.webservice/iewsclient/findpeople/#findpeople_1)(string, int) | Находит контакты, расположенные в глобальном списке адресов (GAL) на сервере. |
| [FindPeople](../../aspose.email.clients.exchange.webservice/iewsclient/findpeople/#findpeople)(string, MailQuery, int) | Находит контакты, расположенные в личном почтовом ящике указанного пользователя на сервере. |
| [FolderExists](../../aspose.email.clients.exchange.webservice/iewsclient/folderexists/#folderexists)(string, string) | Проверяет, существует ли указанная папка. |
| [FolderExists](../../aspose.email.clients.exchange.webservice/iewsclient/folderexists/#folderexists_1)(string, string, out ExchangeFolderInfo) | Проверяет, существует ли указанная папка. |
| [Forward](../../aspose.email.clients.exchange.webservice/iewsclient/forward/)(MailMessage, ExchangeMessageInfo) | Переслать сообщение. |
| [GetCallInfo](../../aspose.email.clients.exchange.webservice/iewsclient/getcallinfo/)(string) | Получает информацию о телефонном звонке по идентификатору вызова |
| [GetContact](../../aspose.email.clients.exchange.webservice/iewsclient/getcontact/#getcontact)(ObjectIdentifier) | Получает информацию о контакте согласно указанному идентификатору. |
| [GetContact](../../aspose.email.clients.exchange.webservice/iewsclient/getcontact/#getcontact_2)(string) | Получает информацию о контакте согласно указанному идентификатору. |
| [GetContact](../../aspose.email.clients.exchange.webservice/iewsclient/getcontact/#getcontact_1)(ObjectIdentifier, ExchangeListContactsOptions) | Получает информацию о контакте согласно указанному идентификатору. |
| [GetContact](../../aspose.email.clients.exchange.webservice/iewsclient/getcontact/#getcontact_3)(string, ExchangeListContactsOptions) | Получает информацию о контакте согласно указанному идентификатору. |
| [GetContacts](../../aspose.email.clients.exchange.webservice/iewsclient/getcontacts/#getcontacts)(string) | Выводит контакты, находящиеся в указанной папке на сервере |
| [GetContacts](../../aspose.email.clients.exchange.webservice/iewsclient/getcontacts/#getcontacts_1)(string, ExchangeListContactsOptions) | Выводит контакты, находящиеся в указанной папке на сервере |
| [GetExchangeType](../../aspose.email.clients.exchange.webservice/iewsclient/getexchangetype/)() | Получает информацию о текущей версии MS Exchange. |
| [GetFolderInfo](../../aspose.email.clients.exchange.webservice/iewsclient/getfolderinfo/)(string) | Получает информацию о папке |
| [GetFolderPermissions](../../aspose.email.clients.exchange.webservice/iewsclient/getfolderpermissions/)(string) | Получает разрешения папки. |
| [GetInboxRules](../../aspose.email.clients.exchange.webservice/iewsclient/getinboxrules/#getinboxrules)() | Получает правила входящих сообщений |
| [GetInboxRules](../../aspose.email.clients.exchange.webservice/iewsclient/getinboxrules/#getinboxrules_1)(string) | Получает правила входящих сообщений |
| [GetMailboxes](../../aspose.email.clients.exchange.webservice/iewsclient/getmailboxes/)() | Список почтовых ящиков с SMTP-адресами. Примечание: максимальное количество возвращаемых контактов — 100. Это ограничение используемой операции EWS. |
| [GetMailboxInfo](../../aspose.email.clients.exchange.webservice/iewsclient/getmailboxinfo/#getmailboxinfo)() | Получает информацию о почтовом ящике. |
| [GetMailboxInfo](../../aspose.email.clients.exchange.webservice/iewsclient/getmailboxinfo/#getmailboxinfo_1)(string) | Получает информацию о почтовом ящике |
| [GetMailboxSize](../../aspose.email.clients.exchange.webservice/iewsclient/getmailboxsize/)() | Получает размер почтового ящика. Обратите внимание, что эта операция выполняется рекурсивно для всех подпапок и может занять некоторое время |
| [GetMailboxSizeEx](../../aspose.email.clients.exchange.webservice/iewsclient/getmailboxsizeex/)(string) | Получает размер почтового ящика. Обратите внимание, что эта операция выполняется рекурсивно для всех подпапок и может занять некоторое время |
| [GetMailTips](../../aspose.email.clients.exchange.webservice/iewsclient/getmailtips/)(GetMailTipsOptions) | Получает подсказки по почте |
| [GetMessageTrackingReport](../../aspose.email.clients.exchange.webservice/iewsclient/getmessagetrackingreport/)(GetMessageTrackingReportOptions) | Получает отчет отслеживания сообщений |
| [GetServerTimeZoneIds](../../aspose.email.clients.exchange.webservice/iewsclient/getservertimezoneids/#getservertimezoneids)() | Метод GetServerTimeZoneIds возвращает информацию о идентификаторах часовых поясов, доступных на сервере Exchange. |
| [GetServerTimeZoneIds](../../aspose.email.clients.exchange.webservice/iewsclient/getservertimezoneids/#getservertimezoneids_1)(IEnumerable&lt;string&gt;) | Метод GetServerTimeZoneIds возвращает информацию о идентификаторах часовых поясов, доступных на сервере Exchange. |
| [GetServerTimeZoneIds](../../aspose.email.clients.exchange.webservice/iewsclient/getservertimezoneids/#getservertimezoneids_2)(params string[]) | Метод GetServerTimeZoneIds возвращает информацию о идентификаторах часовых поясов, доступных на сервере Exchange. |
| [GetUMConfiguration](../../aspose.email.clients.exchange.webservice/iewsclient/getumconfiguration/)() | Получает конфигурацию унифицированных сообщений |
| [GetUserConfiguration](../../aspose.email.clients.exchange.webservice/iewsclient/getuserconfiguration/)(UserConfigurationName) | Получает указанную конфигурацию пользователя |
| [GetVersionInfo](../../aspose.email.clients.exchange.webservice/iewsclient/getversioninfo/)() | Возвращает информацию о версии сервера Exchange |
| [ImpersonateUser](../../aspose.email.clients.exchange.webservice/iewsclient/impersonateuser/)(ItemChoice, string) | Выдает себя за пользователя. |
| [ListAppointments](../../aspose.email.clients.exchange.webservice/iewsclient/listappointments/#listappointments)() | Получает список встреч для папки календаря по умолчанию |
| [ListAppointments](../../aspose.email.clients.exchange.webservice/iewsclient/listappointments/#listappointments_3)(bool) | Получает список встреч для папки календаря по умолчанию |
| [ListAppointments](../../aspose.email.clients.exchange.webservice/iewsclient/listappointments/#listappointments_1)(MailQuery) | Получает список встреч для папки календаря по умолчанию |
| [ListAppointments](../../aspose.email.clients.exchange.webservice/iewsclient/listappointments/#listappointments_4)(string) | Получает список встреч для указанной папки календаря |
| [ListAppointments](../../aspose.email.clients.exchange.webservice/iewsclient/listappointments/#listappointments_2)(MailQuery, bool) | Получает список встреч для папки календаря по умолчанию |
| [ListAppointments](../../aspose.email.clients.exchange.webservice/iewsclient/listappointments/#listappointments_7)(string, bool) | Получает список встреч для указанной папки календаря |
| [ListAppointments](../../aspose.email.clients.exchange.webservice/iewsclient/listappointments/#listappointments_5)(string, MailQuery) | Получает список встреч для указанной папки календаря |
| [ListAppointments](../../aspose.email.clients.exchange.webservice/iewsclient/listappointments/#listappointments_6)(string, MailQuery, bool) | Получает список встреч для указанной папки календаря |
| [ListAppointmentsByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listappointmentsbypage/#listappointmentsbypage_2)(int) | Получает страницу с встречами для папки календаря |
| [ListAppointmentsByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listappointmentsbypage/#listappointmentsbypage_3)(int, int) | Получает страницу с встречами для папки календаря |
| [ListAppointmentsByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listappointmentsbypage/#listappointmentsbypage)(MailQuery, int) | Получает страницу с встречами для папки календаря |
| [ListAppointmentsByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listappointmentsbypage/#listappointmentsbypage_6)(string, int) | Получает страницу с встречами для указанной папки календаря |
| [ListAppointmentsByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listappointmentsbypage/#listappointmentsbypage_1)(MailQuery, int, int) | Получает страницу с встречами для папки календаря |
| [ListAppointmentsByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listappointmentsbypage/#listappointmentsbypage_7)(string, int, int) | Получает страницу с встречами для указанной папки календаря |
| [ListAppointmentsByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listappointmentsbypage/#listappointmentsbypage_4)(string, MailQuery, int) | Получает страницу с встречами для указанной папки календаря |
| [ListAppointmentsByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listappointmentsbypage/#listappointmentsbypage_5)(string, MailQuery, int, int) | Получает страницу с встречами для указанной папки календаря |
| [ListContacts](../../aspose.email.clients.exchange.webservice/iewsclient/listcontacts/#listcontacts)(string) | Выводит контакты, находящиеся в указанной папке на сервере |
| [ListContacts](../../aspose.email.clients.exchange.webservice/iewsclient/listcontacts/#listcontacts_1)(string, IEnumerable&lt;PropertyDescriptor&gt;) | Выводит контакты, находящиеся в указанной папке на сервере |
| [ListDelegates](../../aspose.email.clients.exchange.webservice/iewsclient/listdelegates/)(string) | Перечисляет пользователей, которым предоставлен доступ к указанному почтовому ящику. |
| [ListDistributionLists](../../aspose.email.clients.exchange.webservice/iewsclient/listdistributionlists/)() | Перечислить частные списки рассылки. |
| [ListItems](../../aspose.email.clients.exchange.webservice/iewsclient/listitems/#listitems)(string) | Получить список URI элементов в указанной папке |
| [ListItems](../../aspose.email.clients.exchange.webservice/iewsclient/listitems/#listitems_1)(string, MailQuery) | Получить список URI элементов в указанной папке |
| [ListItems](../../aspose.email.clients.exchange.webservice/iewsclient/listitems/#listitems_3)(string, string) | Получить список URI элементов в указанной папке |
| [ListItems](../../aspose.email.clients.exchange.webservice/iewsclient/listitems/#listitems_2)(string, MailQuery, bool) | Получить список URI элементов в указанной папке |
| [ListItems](../../aspose.email.clients.exchange.webservice/iewsclient/listitems/#listitems_4)(string, string, MailQuery) | Получить список URI элементов в указанной папке |
| [ListItems](../../aspose.email.clients.exchange.webservice/iewsclient/listitems/#listitems_5)(string, string, MailQuery, bool) | Получить список URI элементов в указанной папке |
| [ListMailboxes](../../aspose.email.clients.exchange.webservice/iewsclient/listmailboxes/#listmailboxes)() | Перечисляет почтовые ящики. |
| [ListMailboxes](../../aspose.email.clients.exchange.webservice/iewsclient/listmailboxes/#listmailboxes_1)(string) | Обратите внимание, этот переопределённый метод работает с Exchange Server 2013 и выше. Перечисляет почтовые ящики. |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages)() | Перечислить сообщения во входящей папке. |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_1)(IEnumerable&lt;string&gt;) | Перечислить сообщения в указанной папке. |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_2)(string) | Перечисляет сообщения. |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_7)(string, bool) | Вывести сообщения в указанной папке |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_3)(string, ExchangeListMessagesOptions) | Перечисляет сообщения. |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_8)(string, int) | Перечисляет сообщения. |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_5)(string, MailQuery) | Перечислить сообщения в указанной папке. |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_4)(string, ExchangeListMessagesOptions, IEnumerable&lt;PropertyDescriptor&gt;) | Вывести сообщения в указанной папке |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_9)(string, int, ExchangeListMessagesOptions) | Перечисляет сообщения. |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_10)(string, int, MailQuery) | Перечислить сообщения в указанной папке. |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_6)(string, MailQuery, bool) | Перечислить сообщения в указанной папке. |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_13)(string, string, bool) | Вывести сообщения в указанной папке |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_12)(string, string, MailQuery) | Перечислить сообщения в указанной папке. |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_11)(string, int, MailQuery, bool) | Перечислить сообщения в указанной папке. |
| [ListMessagesByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listmessagesbypage/#listmessagesbypage_4)(string, int) | Перечислить сообщения в указанной папке. |
| [ListMessagesByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listmessagesbypage/#listmessagesbypage)(string, PageInfo) | Перечислить сообщения в указанной папке. |
| [ListMessagesByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listmessagesbypage/#listmessagesbypage_5)(string, int, int) | Перечислить сообщения в указанной папке. |
| [ListMessagesByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listmessagesbypage/#listmessagesbypage_2)(string, MailQuery, int) | Перечислить сообщения в указанной папке. |
| [ListMessagesByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listmessagesbypage/#listmessagesbypage_1)(string, PageInfo, ExchangeListMessagesOptions) | Перечислить сообщения в указанной папке. |
| [ListMessagesByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listmessagesbypage/#listmessagesbypage_6)(string, int, int, ExchangeListMessagesOptions) | Перечислить сообщения в указанной папке. |
| [ListMessagesByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listmessagesbypage/#listmessagesbypage_3)(string, MailQuery, int, int) | Перечислить сообщения в указанной папке. |
| [ListMessagesFromPublicFolder](../../aspose.email.clients.exchange.webservice/iewsclient/listmessagesfrompublicfolder/#listmessagesfrompublicfolder)(ExchangeFolderInfo) | Получить коллекцию сообщений из публичной папки |
| [ListMessagesFromPublicFolder](../../aspose.email.clients.exchange.webservice/iewsclient/listmessagesfrompublicfolder/#listmessagesfrompublicfolder_1)(string) | Получить коллекцию сообщений из публичной папки |
| [ListPublicFolders](../../aspose.email.clients.exchange.webservice/iewsclient/listpublicfolders/)() | Получает коллекцию публичных папок из корневой публичной папки |
| [ListSubFolders](../../aspose.email.clients.exchange.webservice/iewsclient/listsubfolders/#listsubfolders)(ExchangeFolderInfo) | Получает коллекцию дочерних публичных папок от родительской |
| [ListSubFolders](../../aspose.email.clients.exchange.webservice/iewsclient/listsubfolders/#listsubfolders_1)(string) | Получает коллекцию дочерних папок от родительской |
| [ListSubFolders](../../aspose.email.clients.exchange.webservice/iewsclient/listsubfolders/#listsubfolders_2)(string, string) | Получает коллекцию дочерних папок от родительской |
| [ListSubFoldersByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listsubfoldersbypage/#listsubfoldersbypage_1)(string, int) | Ищет указанную папку в заданной родительской папке с постраничным выводом. Метод поддерживает постраничный вывод. Вызывается впервые в цикле постраничного вывода. |
| [ListSubFoldersByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listsubfoldersbypage/#listsubfoldersbypage)(string, PageInfo) | Ищет указанную папку в заданной родительской папке с постраничным выводом. Метод поддерживает постраничный вывод. |
| [ListSubFoldersByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listsubfoldersbypage/#listsubfoldersbypage_2)(string, int, int) | Ищет указанную папку в заданной родительской папке с постраничным выводом. Метод поддерживает постраничный вывод. |
| [ListTasks](../../aspose.email.clients.exchange.webservice/iewsclient/listtasks/#listtasks)() | Получает списки задач Exchange для папки по умолчанию. |
| [ListTasks](../../aspose.email.clients.exchange.webservice/iewsclient/listtasks/#listtasks_1)(string) | Получает списки задач Exchange. |
| [ListTasks](../../aspose.email.clients.exchange.webservice/iewsclient/listtasks/#listtasks_3)(string, int) | Получает списки задач Exchange. |
| [ListTasks](../../aspose.email.clients.exchange.webservice/iewsclient/listtasks/#listtasks_2)(string, MailQuery) | Получает списки задач Exchange. |
| [ListTasks](../../aspose.email.clients.exchange.webservice/iewsclient/listtasks/#listtasks_4)(string, int, MailQuery) | Получает списки задач Exchange. |
| [ListTasks](../../aspose.email.clients.exchange.webservice/iewsclient/listtasks/#listtasks_5)(string, int, MailQuery, bool) | Получает списки задач Exchange. |
| [LoadContactPhoto](../../aspose.email.clients.exchange.webservice/iewsclient/loadcontactphoto/)(ContactPhoto) | Загружает двоичные данные фотографии контакта |
| [MailDisablePublicFolder](../../aspose.email.clients.exchange.webservice/iewsclient/maildisablepublicfolder/)(string) | Отключить почту в публичной папке |
| [MailEnablePublicFolder](../../aspose.email.clients.exchange.webservice/iewsclient/mailenablepublicfolder/)(string) | Включить почтовый доступ к публичной папке |
| [MarkAllItems](../../aspose.email.clients.exchange.webservice/iewsclient/markallitems/#markallitems_2)(bool, params string[]) | Помечает все элементы в указанных папках. |
| [MarkAllItems](../../aspose.email.clients.exchange.webservice/iewsclient/markallitems/#markallitems)(bool, bool, IEnumerable&lt;string&gt;) | Помечает все элементы в указанных папках. |
| [MarkAllItems](../../aspose.email.clients.exchange.webservice/iewsclient/markallitems/#markallitems_1)(bool, bool, params string[]) | Помечает все элементы в указанных папках. |
| [MarkAllItemsAsRead](../../aspose.email.clients.exchange.webservice/iewsclient/markallitemsasread/#markallitemsasread)() | Помечает все элементы в папке «Входящие» как прочитанные без подтверждений. |
| [MarkAllItemsAsRead](../../aspose.email.clients.exchange.webservice/iewsclient/markallitemsasread/#markallitemsasread_1)(IEnumerable&lt;string&gt;) | Помечает все элементы в указанных папках как прочитанные без подтверждений. |
| [MarkAllItemsAsRead](../../aspose.email.clients.exchange.webservice/iewsclient/markallitemsasread/#markallitemsasread_2)(params string[]) | Помечает все элементы в указанных папках как прочитанные без подтверждений. |
| [MarkAllItemsAsUnread](../../aspose.email.clients.exchange.webservice/iewsclient/markallitemsasunread/#markallitemsasunread)() | Помечает все элементы в папке «Входящие» как непрочитанные. |
| [MarkAllItemsAsUnread](../../aspose.email.clients.exchange.webservice/iewsclient/markallitemsasunread/#markallitemsasunread_1)(IEnumerable&lt;string&gt;) | Помечает все элементы в указанных папках как непрочитанные. |
| [MarkAllItemsAsUnread](../../aspose.email.clients.exchange.webservice/iewsclient/markallitemsasunread/#markallitemsasunread_2)(params string[]) | Помечает все элементы в указанных папках как непрочитанные. |
| [MarkAsJunk](../../aspose.email.clients.exchange.webservice/iewsclient/markasjunk/#markasjunk_2)(bool, IEnumerable&lt;string&gt;) | Метод MarkAsJunk перемещает сообщения электронной почты в папку «Спам» и блокирует отправителя сообщения. |
| [MarkAsJunk](../../aspose.email.clients.exchange.webservice/iewsclient/markasjunk/#markasjunk_3)(bool, params string[]) | Метод MarkAsJunk перемещает сообщения электронной почты в папку «Спам» и блокирует отправителя сообщения. |
| [MarkAsJunk](../../aspose.email.clients.exchange.webservice/iewsclient/markasjunk/#markasjunk)(bool, bool, IEnumerable&lt;string&gt;) | Метод MarkAsJunk перемещает сообщения электронной почты в папку «Спам» и блокирует отправителя сообщения. |
| [MarkAsJunk](../../aspose.email.clients.exchange.webservice/iewsclient/markasjunk/#markasjunk_1)(bool, bool, params string[]) | Метод MarkAsJunk перемещает сообщения электронной почты в папку «Спам» и блокирует отправителя сообщения. |
| [MarkAsJunk](../../aspose.email.clients.exchange.webservice/iewsclient/markasjunk/#markasjunk_4)(bool, bool, IEnumerable&lt;string&gt;, out string[], out string[], out string[]) | Метод MarkAsJunk перемещает сообщения электронной почты в папку «Спам» и блокирует отправителя сообщения. |
| [MoveConversationItems](../../aspose.email.clients.exchange.webservice/iewsclient/moveconversationitems/#moveconversationitems)(string, string) | Перемещает элементы беседы в указанную целевую папку |
| [MoveConversationItems](../../aspose.email.clients.exchange.webservice/iewsclient/moveconversationitems/#moveconversationitems_1)(string, string, string) | Перемещает элементы беседы, находящиеся в указанной папке, в указанную целевую папку |
| [MoveItem](../../aspose.email.clients.exchange.webservice/iewsclient/moveitem/)(string, string) | Перемещает элемент в указанную папку |
| [PlayOnPhone](../../aspose.email.clients.exchange.webservice/iewsclient/playonphone/)(string, string) | Операция PlayOnPhone инициирует исходящий звонок и воспроизводит сообщение по телефону. |
| [RemoveHeader](../../aspose.email.clients.exchange.webservice/iewsclient/removeheader/)(string) | Удалить WebHeader из WebHeaderCollection в запросе EWS. |
| [Reply](../../aspose.email.clients.exchange.webservice/iewsclient/reply/)(MailMessage, ExchangeMessageInfo) | Ответить на сообщение отправителя. |
| [ReplyAll](../../aspose.email.clients.exchange.webservice/iewsclient/replyall/)(MailMessage, ExchangeMessageInfo) | Ответить отправителю и всем получателям сообщения. |
| [ResetImpersonation](../../aspose.email.clients.exchange.webservice/iewsclient/resetimpersonation/)() | Сбрасывает имитацию. |
| [ResetSubscription](../../aspose.email.clients.exchange.webservice/iewsclient/resetsubscription/)() | Сбросить все подписки |
| [ResolveContact](../../aspose.email.clients.exchange.webservice/iewsclient/resolvecontact/)(string) | Разрешает неоднозначные имена почтовых ящиков. |
| [ResolveContacts](../../aspose.email.clients.exchange.webservice/iewsclient/resolvecontacts/#resolvecontacts)(string) | Разрешает неоднозначные отображаемые имена почтовых ящиков. Примечание: максимальное количество возвращаемых контактов — 100. Это ограничение используемой команды Exchange. |
| [ResolveContacts](../../aspose.email.clients.exchange.webservice/iewsclient/resolvecontacts/#resolvecontacts_1)(string, ExchangeListContactsOptions) | Разрешает неоднозначные адреса электронной почты и отображаемые имена Примечание: максимальное количество возвращаемых контактов — 100. Это ограничение используемой операции EWS. |
| [Restore](../../aspose.email.clients.exchange.webservice/iewsclient/restore/)(PersonalStorage, RestoreSettings) | Восстанавливает указанные папки Exchange из данного личного хранилища. |
| [SaveMessage](../../aspose.email.clients.exchange.webservice/iewsclient/savemessage/#savemessage)(string, Stream) | Сохраняет сообщение. |
| [SaveMessage](../../aspose.email.clients.exchange.webservice/iewsclient/savemessage/#savemessage_1)(string, string) | Сохраняет сообщение. |
| [Send](../../aspose.email.clients.exchange.webservice/iewsclient/send/#send)(MailMessage) | Отправляет указанное сообщение. |
| [Send](../../aspose.email.clients.exchange.webservice/iewsclient/send/#send_1)(MailMessage, FollowUpOptions) | Отправляет сообщение. |
| [Send](../../aspose.email.clients.exchange.webservice/iewsclient/send/#send_2)(string, string, string, string) | Отправляет указанное сообщение |
| [SetConversationReadState](../../aspose.email.clients.exchange.webservice/iewsclient/setconversationreadstate/#setconversationreadstate)(string, bool) | Устанавливает состояние прочтения элементов беседы в указанное значение |
| [SetConversationReadState](../../aspose.email.clients.exchange.webservice/iewsclient/setconversationreadstate/#setconversationreadstate_1)(string, string, bool) | Устанавливает состояние прочтения элементов беседы, находящихся в указанной папке, в указанное значение |
| [SetReadFlag](../../aspose.email.clients.exchange.webservice/iewsclient/setreadflag/#setreadflag)(string) | Устанавливает флаг прочтения. |
| [SetReadFlag](../../aspose.email.clients.exchange.webservice/iewsclient/setreadflag/#setreadflag_1)(string, bool) | Помечает указанное сообщение как прочитанное. |
| [SyncFolder](../../aspose.email.clients.exchange.webservice/iewsclient/syncfolder/#syncfolder_1)(string) | Получает изменения элементов и подпапок в указанной папке. |
| [SyncFolder](../../aspose.email.clients.exchange.webservice/iewsclient/syncfolder/#syncfolder)(SyncState) | Получает изменения элементов в указанной папке. |
| [SyncFolder](../../aspose.email.clients.exchange.webservice/iewsclient/syncfolder/#syncfolder_3)(string, string) | Получает изменения элементов в указанной папке. |
| [SyncFolder](../../aspose.email.clients.exchange.webservice/iewsclient/syncfolder/#syncfolder_2)(string, SyncFolderType) | Получает изменения элементов и подпапок в указанной папке. |
| [SyncFolder](../../aspose.email.clients.exchange.webservice/iewsclient/syncfolder/#syncfolder_4)(string, string, IEnumerable&lt;string&gt;) | Получает изменения элементов в указанной папке. |
| [UpdateAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/updateappointment/#updateappointment)(Appointment) | Обновляет встречу. |
| [UpdateAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/updateappointment/#updateappointment_2)(MapiCalendar) | Обновляет встречу. |
| [UpdateAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/updateappointment/#updateappointment_1)(Appointment, string) | Обновляет встречу. |
| [UpdateAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/updateappointment/#updateappointment_3)(MapiCalendar, string) | Обновляет встречу. |
| [UpdateContact](../../aspose.email.clients.exchange.webservice/iewsclient/updatecontact/#updatecontact_1)(Contact) | Обновляет элемент контакта в хранилище Exchange. |
| [UpdateContact](../../aspose.email.clients.exchange.webservice/iewsclient/updatecontact/#updatecontact)(MapiContact) | Обновляет элемент контакта в хранилище Exchange. |
| [UpdateDelegate](../../aspose.email.clients.exchange.webservice/iewsclient/updatedelegate/)(ExchangeDelegateUser, string) | Обновляет параметры делегированного пользователя, которому предоставлен доступ к указанному почтовому ящику. |
| [UpdateDelegates](../../aspose.email.clients.exchange.webservice/iewsclient/updatedelegates/)(ExchangeDelegateUserCollection, string) | Обновляет параметры делегированных пользователей, которым предоставлен доступ к указанному почтовому ящику. |
| [UpdateInboxRule](../../aspose.email.clients.exchange.webservice/iewsclient/updateinboxrule/#updateinboxrule)(InboxRule) | Обновляет указанное правило входящих сообщений |
| [UpdateInboxRule](../../aspose.email.clients.exchange.webservice/iewsclient/updateinboxrule/#updateinboxrule_1)(InboxRule, string) | Обновляет указанное правило входящих сообщений |
| [UpdateItems](../../aspose.email.clients.exchange.webservice/iewsclient/updateitems/)(ExchangeStreamedItem[], string) | Обновляет указанные элементы в почтовом ящике |
| [UpdateNote](../../aspose.email.clients.exchange.webservice/iewsclient/updatenote/#updatenote)(MapiNote) | Обновляет указанную заметку. |
| [UpdateNote](../../aspose.email.clients.exchange.webservice/iewsclient/updatenote/#updatenote_1)(string, MapiNote) | Обновляет указанную заметку. |
| [UpdateNote](../../aspose.email.clients.exchange.webservice/iewsclient/updatenote/#updatenote_2)(string, MapiNote, IEnumerable&lt;PropertyDescriptor&gt;) | Обновляет указанную заметку. |
| [UpdateSubscription](../../aspose.email.clients.exchange.webservice/iewsclient/updatesubscription/)() | Обновляет подписки |
| [UpdateTask](../../aspose.email.clients.exchange.webservice/iewsclient/updatetask/#updatetask_3)(ExchangeTask) | Обновляет указанную задачу. |
| [UpdateTask](../../aspose.email.clients.exchange.webservice/iewsclient/updatetask/#updatetask)(MapiTask) | Обновляет указанную задачу. |
| [UpdateTask](../../aspose.email.clients.exchange.webservice/iewsclient/updatetask/#updatetask_4)(ExchangeTask, UpdateTaskOptions) | Обновляет указанную задачу. |
| [UpdateTask](../../aspose.email.clients.exchange.webservice/iewsclient/updatetask/#updatetask_1)(string, MapiTask) | Обновляет указанную задачу. |
| [UpdateTask](../../aspose.email.clients.exchange.webservice/iewsclient/updatetask/#updatetask_2)(string, MapiTask, IEnumerable&lt;PropertyDescriptor&gt;) | Обновляет указанную задачу. |
| [UpdateUserConfiguration](../../aspose.email.clients.exchange.webservice/iewsclient/updateuserconfiguration/)(UserConfiguration) | Обновляет указанную конфигурацию пользователя |

## События

| Имя | Описание |
| --- | --- |
| event [CalendarFolderServerNotifications](../../aspose.email.clients.exchange.webservice/iewsclient/calendarfolderservernotifications/) | Происходит, когда возникает указанный тип события для папки Календарь. |
| event [ContactsFolderServerNotifications](../../aspose.email.clients.exchange.webservice/iewsclient/contactsfolderservernotifications/) | Происходит, когда возникает указанный тип события для папки Контакты. |
| event [DeletedItemsFolderServerNotifications](../../aspose.email.clients.exchange.webservice/iewsclient/deleteditemsfolderservernotifications/) | Происходит, когда возникает указанный тип события для папки Удалённые элементы. |
| event [DraftsFolderServerNotifications](../../aspose.email.clients.exchange.webservice/iewsclient/draftsfolderservernotifications/) | Происходит, когда возникает указанный тип события для папки Черновики. |
| event [InboxFolderServerNotifications](../../aspose.email.clients.exchange.webservice/iewsclient/inboxfolderservernotifications/) | Происходит, когда возникает указанный тип события для папки Входящие. |
| event [ItemSent](../../aspose.email.clients.exchange.webservice/iewsclient/itemsent/) | Возникает, когда элемент отправлен и сохранён в папке Отправленные. |
| event [JournalFolderServerNotifications](../../aspose.email.clients.exchange.webservice/iewsclient/journalfolderservernotifications/) | Происходит, когда возникает указанный тип события для папки Журнал. |
| event [NotesFolderServerNotifications](../../aspose.email.clients.exchange.webservice/iewsclient/notesfolderservernotifications/) | Происходит, когда возникает указанный тип события для папки Заметки. |
| event [OutboxFolderServerNotifications](../../aspose.email.clients.exchange.webservice/iewsclient/outboxfolderservernotifications/) | Происходит, когда возникает указанный тип события для папки Исходящие. |
| event [RootFolderServerNotifications](../../aspose.email.clients.exchange.webservice/iewsclient/rootfolderservernotifications/) | Происходит, когда возникает указанный тип события для корневой папки. |
| event [SentItemsFolderServerNotifications](../../aspose.email.clients.exchange.webservice/iewsclient/sentitemsfolderservernotifications/) | Происходит, когда возникает указанный тип события для папки Отправленные. |
| event [TasksFolderServerNotifications](../../aspose.email.clients.exchange.webservice/iewsclient/tasksfolderservernotifications/) | Происходит, когда возникает указанный тип события для папки Задачи. |

### См. также

* interface [IExchangeClientBase](../../aspose.email.clients.exchange/iexchangeclientbase/)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../aspose.email.clients.exchange.webservice/)
* assembly [Aspose.Email](../../)


