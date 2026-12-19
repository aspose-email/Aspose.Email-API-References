---
title: "IEWSClient"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет интерфейс клиента Exchange."
type: docs
weight: 777
url: /ru/java/com.aspose.email/iewsclient/
---

**All Implemented Interfaces:**
[com.aspose.email.IExchangeClientBase](../../com.aspose.email/iexchangeclientbase)
```
public interface IEWSClient extends IExchangeClientBase
```

Представляет интерфейс клиента Exchange.
## Методы

| Метод | Описание |
| --- | --- |
| [addHeader(String name, String value)](#addHeader-java.lang.String-java.lang.String-) | Добавляет имя и значение в WebHeaderCollection в запросе EWS. |
| [addToDistributionList(ExchangeDistributionList distributionList, MailAddressCollection members)](#addToDistributionList-com.aspose.email.ExchangeDistributionList-com.aspose.email.MailAddressCollection-) | Добавляет участников в список рассылки. |
| [appendMapiMessages(String folderUri, Iterable<MapiMessage> messages)](#appendMapiMessages-java.lang.String-java.lang.Iterable-com.aspose.email.MapiMessage--) | Загружает сообщения MAPI в указанный каталог |
| [appendMessage(MailMessage message)](#appendMessage-com.aspose.email.MailMessage-) | Загружает почтовое сообщение в папку Входящие |
| [appendMessage(MapiMessage mapiMessage)](#appendMessage-com.aspose.email.MapiMessage-) | Загружает почтовое сообщение в указанный каталог |
| [appendMessage(MapiMessage mapiMessage, boolean markAsSent)](#appendMessage-com.aspose.email.MapiMessage-boolean-) | Загружает почтовое сообщение в указанный каталог |
| [appendMessage(String folderUri, MailMessage message)](#appendMessage-java.lang.String-com.aspose.email.MailMessage-) | Загружает почтовое сообщение в указанный каталог |
| [appendMessage(String folder, MapiMessage mapiMessage, boolean markAsSent)](#appendMessage-java.lang.String-com.aspose.email.MapiMessage-boolean-) | Загружает почтовое сообщение в указанный каталог |
| [appendMessages(MailMessage[] messages)](#appendMessages-com.aspose.email.MailMessage...-) | Загружает почтовое сообщение в указанный каталог |
| [appendMessages(Iterable<MailMessage> messages)](#appendMessages-java.lang.Iterable-com.aspose.email.MailMessage--) | Загружает почтовое сообщение в указанный каталог |
| [appendMessages(String folderUri, MailMessage[] messages)](#appendMessages-java.lang.String-com.aspose.email.MailMessage...-) | Загружает почтовое сообщение в указанный каталог |
| [appendMessages(String folderUri, Iterable<MailMessage> messages)](#appendMessages-java.lang.String-java.lang.Iterable-com.aspose.email.MailMessage--) | Загружает почтовое сообщение в указанный каталог |
| [archiveItem(String sourceFolderUri, Appointment appointment)](#archiveItem-java.lang.String-com.aspose.email.Appointment-) | Операция ArchiveItem перемещает элемент в архивный почтовый ящик пользователя. |
| [archiveItem(String sourceFolderUri, ExchangeTask task)](#archiveItem-java.lang.String-com.aspose.email.ExchangeTask-) | Операция ArchiveItem перемещает элемент в архивный почтовый ящик пользователя. |
| [archiveItem(String sourceFolderUri, MapiMessageItemBase item)](#archiveItem-java.lang.String-com.aspose.email.MapiMessageItemBase-) | Операция ArchiveItem перемещает элемент в архивный почтовый ящик пользователя. |
| [archiveItem(String sourceFolderUri, String uniqueId)](#archiveItem-java.lang.String-java.lang.String-) | Операция ArchiveItem перемещает элемент в архивный почтовый ящик пользователя. |
| [backup(ExchangeFolderInfoCollection folders, OutputStream stream, int options)](#backup-com.aspose.email.ExchangeFolderInfoCollection-java.io.OutputStream-int-) | Создаёт резервные копии содержимого указанных папок |
| [backup(ExchangeFolderInfoCollection folders, String fileName, int options)](#backup-com.aspose.email.ExchangeFolderInfoCollection-java.lang.String-int-) | Создаёт резервные копии содержимого указанных папок |
| [cancelAppointment(Appointment appointment)](#cancelAppointment-com.aspose.email.Appointment-) | Отменяет встречу. |
| [cancelAppointment(Appointment appointment, String folderUri)](#cancelAppointment-com.aspose.email.Appointment-java.lang.String-) | Отменяет встречу. |
| [cancelAppointment(MapiCalendar appointment)](#cancelAppointment-com.aspose.email.MapiCalendar-) | Отменяет встречу. |
| [cancelAppointment(MapiCalendar appointment, String folderUri)](#cancelAppointment-com.aspose.email.MapiCalendar-java.lang.String-) | Отменяет встречу. |
| [cancelAppointment(String uniqueId)](#cancelAppointment-java.lang.String-) | Отменяет существующее собрание в календаре организатора |
| [cancelAppointment(String uniqueId, String folderUri)](#cancelAppointment-java.lang.String-java.lang.String-) | Отменяет существующее собрание в календаре организатора |
| [checkUserAvailability(System.Collections.Specialized.StringCollection users, DateRange timeWindow)](#checkUserAvailability-com.aspose.ms.System.Collections.Specialized.StringCollection-com.aspose.email.DateRange-) | Проверяет доступность пользователей в указанном временном интервале. |
| [checkUserAvailability(String user, DateRange timeWindow)](#checkUserAvailability-java.lang.String-com.aspose.email.DateRange-) | Проверяет доступность пользователя в указанном временном интервале. |
| [closeAccess(ExchangeDelegateUser delegateUser, String mailbox)](#closeAccess-com.aspose.email.ExchangeDelegateUser-java.lang.String-) | Закрывает доступ к указанному почтовому ящику для указанного пользователя. |
| [closeAccess(ExchangeDelegateUserCollection delegateUsers, String mailbox)](#closeAccess-com.aspose.email.ExchangeDelegateUserCollection-java.lang.String-) | Закрывает доступ к указанному почтовому ящику для указанного пользователя. |
| [closeAccess(ExchangeFolderUserInfo userInfo, String mailbox)](#closeAccess-com.aspose.email.ExchangeFolderUserInfo-java.lang.String-) | Закрывает доступ к указанному почтовому ящику для указанного пользователя. |
| [closeAccess(String delegateSmtpAddress, String mailbox)](#closeAccess-java.lang.String-java.lang.String-) | Закрывает доступ к указанному почтовому ящику для указанного пользователя. |
| [copyConversationItems(String conversationId, String destinationFolderId)](#copyConversationItems-java.lang.String-java.lang.String-) | Копирует элементы разговора в указанный целевой каталог |
| [copyConversationItems(String conversationId, String contextFolderId, String destinationFolderId)](#copyConversationItems-java.lang.String-java.lang.String-java.lang.String-) | Копирует элементы разговора, находящиеся в указанной папке, в указанный целевой каталог |
| [copyItem(String itemUri, String destinationFolderUri)](#copyItem-java.lang.String-java.lang.String-) | Копирует элемент в указанный каталог |
| [createAppointment(Appointment appointment)](#createAppointment-com.aspose.email.Appointment-) | Создаёт встречу. |
| [createAppointment(Appointment appointment, String folderUri)](#createAppointment-com.aspose.email.Appointment-java.lang.String-) | Создаёт встречу. |
| [createAppointment(MapiCalendar appointment, String folderUri, boolean suppressInvitations)](#createAppointment-com.aspose.email.MapiCalendar-java.lang.String-boolean-) | Создаёт встречу. |
| [createCalendarSharingInvitationMessage(String recipient)](#createCalendarSharingInvitationMessage-java.lang.String-) | Создаёт сообщение‑приглашение для совместного использования календаря. |
| [createContact(Contact contact)](#createContact-com.aspose.email.Contact-) | Создаёт элемент контакта в хранилище Exchange. |
| [createContact(String folderUri, Contact contact)](#createContact-java.lang.String-com.aspose.email.Contact-) | Создаёт элемент контакта в указанной папке. |
| [createDistributionList(ExchangeDistributionList distributionList, MailAddressCollection members)](#createDistributionList-com.aspose.email.ExchangeDistributionList-com.aspose.email.MailAddressCollection-) | Создаёт приватный список рассылки. |
| [createFolder(String name)](#createFolder-java.lang.String-) | Создаёт новую папку в корневой папке. |
| [createFolder(String name, int folderType)](#createFolder-java.lang.String-int-) | Создаёт новую папку в корневой папке. |
| [createFolder(String parentFolderUri, String name)](#createFolder-java.lang.String-java.lang.String-) | Создаёт новую папку с указанным именем в указанной родительской папке. |
| [createFolder(String parentFolderUri, String name, ExchangeFolderPermissionCollection permissions)](#createFolder-java.lang.String-java.lang.String-com.aspose.email.ExchangeFolderPermissionCollection-) | Создаёт новую папку |
| [createFolder(String parentFolderUri, String name, ExchangeFolderPermissionCollection permissions, String folderClass)](#createFolder-java.lang.String-java.lang.String-com.aspose.email.ExchangeFolderPermissionCollection-java.lang.String-) | Создаёт новую папку |
| [createFolder(String parentFolderUri, String name, int folderType)](#createFolder-java.lang.String-java.lang.String-int-) | Создаёт новую папку |
| [createInboxRule(InboxRule rule)](#createInboxRule-com.aspose.email.InboxRule-) | Создает указанное правило входящих |
| [createInboxRule(InboxRule rule, String mailbox)](#createInboxRule-com.aspose.email.InboxRule-java.lang.String-) | Создает указанное правило входящих |
| [createItem(MapiMessageItemBase item)](#createItem-com.aspose.email.MapiMessageItemBase-) | Создает указанный элемент в папке элементов по умолчанию. |
| [createItem(String folderUri, MapiMessageItemBase item)](#createItem-java.lang.String-com.aspose.email.MapiMessageItemBase-) | Создает указанный элемент в указанной папке. |
| [createItems(ExchangeStreamedItem[] items, String parentFolderUri)](#createItems-com.aspose.email.ExchangeStreamedItem---java.lang.String-) | Создает указанные элементы в указанной папке |
| [createPublicFolder(String name, ExchangeFolderPermissionCollection permissions)](#createPublicFolder-java.lang.String-com.aspose.email.ExchangeFolderPermissionCollection-) | Создает указанную общедоступную папку в корневой общедоступной папке |
| [createPublicFolder(String name, ExchangeFolderPermissionCollection permissions, int folderType)](#createPublicFolder-java.lang.String-com.aspose.email.ExchangeFolderPermissionCollection-int-) | Создает указанную общедоступную папку в корневой общедоступной папке |
| [createPublicFolder(String parentFolderUri, String name, ExchangeFolderPermissionCollection permissions)](#createPublicFolder-java.lang.String-java.lang.String-com.aspose.email.ExchangeFolderPermissionCollection-) | Создает указанную общедоступную папку в корневой общедоступной папке |
| [createTask(ExchangeTask task)](#createTask-com.aspose.email.ExchangeTask-) | Создает указанную задачу в папке задач по умолчанию. |
| [createTask(String folder, ExchangeTask task)](#createTask-java.lang.String-com.aspose.email.ExchangeTask-) | Создает указанную задачу в указанной папке. |
| [createUserConfiguration(UserConfiguration userConfiguration)](#createUserConfiguration-com.aspose.email.UserConfiguration-) | Создает указанную пользовательскую конфигурацию |
| [delegateAccess(ExchangeDelegateUser delegateUser, String mailbox)](#delegateAccess-com.aspose.email.ExchangeDelegateUser-java.lang.String-) | Предоставляет доступ к указанному почтовому ящику указанному пользователю. |
| [delegateAccess(ExchangeDelegateUserCollection delegateUsers, String mailbox)](#delegateAccess-com.aspose.email.ExchangeDelegateUserCollection-java.lang.String-) | Предоставляет доступ к почтовому ящику указанным пользователям. |
| [delegateAccess(String delegateSmtpAddress, int permissionLevel, String mailbox)](#delegateAccess-java.lang.String-int-java.lang.String-) | Предоставляет доступ к основному почтовому ящику указанному пользователю. |
| [deleteConversationItems(String conversationId)](#deleteConversationItems-java.lang.String-) | Удаляет все элементы указанного разговора |
| [deleteConversationItems(String conversationId, String contextFolderId)](#deleteConversationItems-java.lang.String-java.lang.String-) | Удаляет элементы разговора, находящиеся в указанной папке |
| [deleteDistributionList(ExchangeDistributionList distributionList, boolean deletePermanently)](#deleteDistributionList-com.aspose.email.ExchangeDistributionList-boolean-) | Удаляет список рассылки. |
| [deleteFolder(String folderUri)](#deleteFolder-java.lang.String-) | Удаляет папку. |
| [deleteFolder(String folderUri, boolean deletePermanently)](#deleteFolder-java.lang.String-boolean-) | Удаляет папку. |
| [deleteFolders(ExchangeFolderInfoCollection folders)](#deleteFolders-com.aspose.email.ExchangeFolderInfoCollection-) | Удаляет указанные папки. |
| [deleteFolders(ExchangeFolderInfoCollection folders, boolean deletePermanently)](#deleteFolders-com.aspose.email.ExchangeFolderInfoCollection-boolean-) | Удаляет указанные папки. |
| [deleteFolders(System.Collections.Specialized.StringCollection folderUris)](#deleteFolders-com.aspose.ms.System.Collections.Specialized.StringCollection-) | Удаляет указанные папки. |
| [deleteFolders(System.Collections.Specialized.StringCollection folderUris, boolean deletePermanently)](#deleteFolders-com.aspose.ms.System.Collections.Specialized.StringCollection-boolean-) | Удаляет папку. |
| [deleteFromDistributionList(ExchangeDistributionList distributionList, MailAddressCollection members)](#deleteFromDistributionList-com.aspose.email.ExchangeDistributionList-com.aspose.email.MailAddressCollection-) | Удаляет участников из списка рассылки. |
| [deleteInboxRule(String ruleId)](#deleteInboxRule-java.lang.String-) | Удаляет указанное правило входящих. |
| [deleteInboxRule(String ruleId, String mailbox)](#deleteInboxRule-java.lang.String-java.lang.String-) | Удаляет указанное правило входящих. |
| [deleteItem(String itemUri, DeletionOptions options)](#deleteItem-java.lang.String-com.aspose.email.DeletionOptions-) | Удаляет указанный элемент. |
| [deleteItems(Iterable<String> itemUris, DeletionOptions options)](#deleteItems-java.lang.Iterable-java.lang.String--com.aspose.email.DeletionOptions-) | Удаляет указанные элементы. |
| [deleteUserConfiguration(UserConfigurationName userConfigurationName)](#deleteUserConfiguration-com.aspose.email.UserConfigurationName-) | Удаляет указанную пользовательскую конфигурацию. |
| [disconnectPhoneCall(String callId)](#disconnectPhoneCall-java.lang.String-) | Отключает телефонный звонок, указанный по идентификатору. |
| [emptyFolder(String folderUri)](#emptyFolder-java.lang.String-) | Очищает указанную папку. |
| [emptyFolder(String folderUri, int options)](#emptyFolder-java.lang.String-int-) | Очищает указанную папку |
| [expandDistributionList(MailAddress mailAddress)](#expandDistributionList-com.aspose.email.MailAddress-) | Разворачивает участников публичного списка рассылки. |
| [exportItems(String[] itemIds)](#exportItems-java.lang.String...-) | Экспортирует указанные элементы из почтового ящика |
| [fetchAppointment(String appointmentUri)](#fetchAppointment-java.lang.String-) | Получить указанную встречу с сервера. |
| [fetchAppointment(String appointmentUri, String folderUri)](#fetchAppointment-java.lang.String-java.lang.String-) | Получить указанную встречу с сервера. |
| [fetchAttachment(String attachmentUri)](#fetchAttachment-java.lang.String-) | Получает вложение |
| [fetchContact(String contactUri)](#fetchContact-java.lang.String-) | Получает объект [MapiContact](../../com.aspose.email/mapicontact) |
| [fetchContact(String contactUri, Iterable<PropertyDescriptor> customProperties)](#fetchContact-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | Получает объект [MapiContact](../../com.aspose.email/mapicontact) |
| [fetchConversationMessages(String conversationId)](#fetchConversationMessages-java.lang.String-) | Получает указанные сообщения беседы |
| [fetchDistributionList(ExchangeDistributionList distributionList)](#fetchDistributionList-com.aspose.email.ExchangeDistributionList-) | Получает участников приватного списка рассылки. |
| [fetchItem(String uri)](#fetchItem-java.lang.String-) | Извлекает полный элемент с вложениями. |
| [fetchItem(String uri, Iterable<PropertyDescriptor> extendedProperties)](#fetchItem-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | Извлекает полный элемент с вложениями. |
| [fetchMapiCalendar(Iterable<String> calendarUris)](#fetchMapiCalendar-java.lang.Iterable-java.lang.String--) | Получает массив объектов [MapiCalendar](../../com.aspose.email/mapicalendar). |
| [fetchMapiCalendar(Iterable<String> calendarUris, Iterable<PropertyDescriptor> customProperties)](#fetchMapiCalendar-java.lang.Iterable-java.lang.String--java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | Получает массив объектов [MapiCalendar](../../com.aspose.email/mapicalendar). |
| [fetchMapiCalendar(String calendarUri)](#fetchMapiCalendar-java.lang.String-) | Получает объект [MapiCalendar](../../com.aspose.email/mapicalendar). |
| [fetchMapiCalendar(String calendarUri, Iterable<PropertyDescriptor> customProperties)](#fetchMapiCalendar-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | Получает объект [MapiCalendar](../../com.aspose.email/mapicalendar). |
| [fetchMapiMessage(String uri)](#fetchMapiMessage-java.lang.String-) | Получает указанное сообщение |
| [fetchMapiMessage(String uri, Iterable<PropertyDescriptor> extendedProperties)](#fetchMapiMessage-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | Получает указанное сообщение |
| [fetchMapiMessages(Iterable<String> uris)](#fetchMapiMessages-java.lang.Iterable-java.lang.String--) | Получает указанные сообщения |
| [fetchMapiMessages(Iterable<String> uris, Iterable<PropertyDescriptor> extendedProperties)](#fetchMapiMessages-java.lang.Iterable-java.lang.String--java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | Получает указанные сообщения |
| [fetchMapiNote(String noteUri)](#fetchMapiNote-java.lang.String-) | Получает объект [MapiNote](../../com.aspose.email/mapinote). |
| [fetchMapiNote(String noteUri, Iterable<PropertyDescriptor> customProperties)](#fetchMapiNote-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | Получает объект [MapiNote](../../com.aspose.email/mapinote). |
| [fetchMapiNotes(Iterable<String> noteUris)](#fetchMapiNotes-java.lang.Iterable-java.lang.String--) | Получает массив объектов [MapiNote](../../com.aspose.email/mapinote). |
| [fetchMapiNotes(Iterable<String> noteUris, Iterable<PropertyDescriptor> customProperties)](#fetchMapiNotes-java.lang.Iterable-java.lang.String--java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | Получает массив объектов [MapiNote](../../com.aspose.email/mapinote). |
| [fetchMapiTask(String taskUri)](#fetchMapiTask-java.lang.String-) | Получает объект [MapiTask](../../com.aspose.email/mapitask). |
| [fetchMapiTask(String taskUri, Iterable<PropertyDescriptor> customProperties)](#fetchMapiTask-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | Получает объект [MapiTask](../../com.aspose.email/mapitask). |
| [fetchMapiTasks(Iterable<String> taskUris)](#fetchMapiTasks-java.lang.Iterable-java.lang.String--) | Получает массив объектов [MapiTask](../../com.aspose.email/mapitask). |
| [fetchMapiTasks(Iterable<String> taskUris, Iterable<PropertyDescriptor> customProperties)](#fetchMapiTasks-java.lang.Iterable-java.lang.String--java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | Получает массив объектов [MapiTask](../../com.aspose.email/mapitask). |
| [fetchMessage(String messageUri)](#fetchMessage-java.lang.String-) | Получает сообщение. |
| [fetchMessage(String messageUri, Iterable<PropertyDescriptor> extendedProperties)](#fetchMessage-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | Получает сообщение с сервера |
| [fetchMessages(ExchangeMessageInfoCollection messageInfos)](#fetchMessages-com.aspose.email.ExchangeMessageInfoCollection-) | Получает указанные сообщения |
| [fetchMessages(System.Collections.Specialized.StringCollection messageUris)](#fetchMessages-com.aspose.ms.System.Collections.Specialized.StringCollection-) | Получает указанные сообщения |
| [fetchMessages(Iterable<String> uris)](#fetchMessages-java.lang.Iterable-java.lang.String--) | Получает указанные сообщения |
| [fetchMessages(Iterable<String> uris, Iterable<PropertyDescriptor> extendedProperties)](#fetchMessages-java.lang.Iterable-java.lang.String--java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | Получает указанные сообщения |
| [fetchTask(String taskUri)](#fetchTask-java.lang.String-) | Получает указанную задачу. |
| [findConversations(String folderId)](#findConversations-java.lang.String-) | Находит беседы в указанной папке |
| [findMessageTrackingReport(FindMessageTrackingReportOptions options)](#findMessageTrackingReport-com.aspose.email.FindMessageTrackingReportOptions-) | Находит сообщения, соответствующие указанным критериям. |
| [findPeople(String folderUri, MailQuery query, int maxNumberOfItems)](#findPeople-java.lang.String-com.aspose.email.MailQuery-int-) | Находит контакты, находящиеся в личном почтовом ящике указанного пользователя на сервере. |
| [findPeople(String queryString, int maxNumberOfItems)](#findPeople-java.lang.String-int-) | Находит контакты, находящиеся в глобальном списке адресов (GAL) на сервере. |
| [folderExists(String parentFolderUri, String folderName)](#folderExists-java.lang.String-java.lang.String-) | Проверяет, существует ли указанная папка. |
| [folderExists(String parentFolderUri, String folderName, ExchangeFolderInfo[] folder)](#folderExists-java.lang.String-java.lang.String-com.aspose.email.ExchangeFolderInfo---) | Проверяет, существует ли указанная папка. |
| [forward(MailMessage message, ExchangeMessageInfo referencedMessage)](#forward-com.aspose.email.MailMessage-com.aspose.email.ExchangeMessageInfo-) | Переслать сообщение. |
| [forward(MailMessage message, String referencedUri)](#forward-com.aspose.email.MailMessage-java.lang.String-) | Переслать сообщение. |
| [getCalendarFolderEventFilter()](#getCalendarFolderEventFilter--) | Указывает типы событий для папки календаря |
| [getCallInfo(String callId)](#getCallInfo-java.lang.String-) | Получает информацию о телефонном звонке по идентификатору вызова |
| [getContact(ObjectIdentifier contactId)](#getContact-com.aspose.email.ObjectIdentifier-) | Получает информацию о контакте согласно указанному идентификатору. |
| [getContact(ObjectIdentifier contactId, int options)](#getContact-com.aspose.email.ObjectIdentifier-int-) | Получает информацию о контакте согласно указанному идентификатору. |
| [getContact(String contactId)](#getContact-java.lang.String-) | Получает информацию о контакте согласно указанному идентификатору. |
| [getContact(String contactId, int options)](#getContact-java.lang.String-int-) | Получает информацию о контакте согласно указанному идентификатору. |
| [getContacts(String folder)](#getContacts-java.lang.String-) | Выводит список контактов, находящихся в указанной папке на сервере |
| [getContacts(String folder, int options)](#getContacts-java.lang.String-int-) | Выводит список контактов, находящихся в указанной папке на сервере |
| [getContactsFolderEventFilter()](#getContactsFolderEventFilter--) | Указывает типы событий для папки Контакты |
| [getCurrentCalendarFolderUri()](#getCurrentCalendarFolderUri--) | Получает или задаёт URI текущей папки календаря |
| [getDeletedItemsFolderEventFilter()](#getDeletedItemsFolderEventFilter--) | Указывает типы событий для папки Удалённые элементы |
| [getDraftsFolderEventFilter()](#getDraftsFolderEventFilter--) | Указывает типы событий для папки Черновики |
| [getEnableDecompression()](#getEnableDecompression--) | Получает или задаёт значение, указывающее, включено ли распаковывание |
| [getExchangeType()](#getExchangeType--) | Получает информацию о текущей версии MS Exchange. |
| [getFolderInfo(String folder)](#getFolderInfo-java.lang.String-) | Получает информацию о папке |
| [getFolderPermissions(String folderUrl)](#getFolderPermissions-java.lang.String-) | Получает разрешения папки. |
| [getHeaders()](#getHeaders--) | Получает массив пар имя‑значение, которые добавляются в WebHeaderCollection в запросе EWS. |
| [getInboxFolderEventFilter()](#getInboxFolderEventFilter--) | Указывает типы событий для папки Входящие |
| [getInboxRules()](#getInboxRules--) | Получает правила входящих сообщений |
| [getInboxRules(String mailbox)](#getInboxRules-java.lang.String-) | Получает правила входящих сообщений |
| [getJournalFolderEventFilter()](#getJournalFolderEventFilter--) | Указывает типы событий для папки Журнал |
| [getLogFileName()](#getLogFileName--) | Получает или задает имя файла журнала. |
| [getMailTips(GetMailTipsOptions options)](#getMailTips-com.aspose.email.GetMailTipsOptions-) | Получает подсказки по почте |
| [getMailboxInfo()](#getMailboxInfo--) | Получает информацию о почтовом ящике. |
| [getMailboxInfo(String mailbox)](#getMailboxInfo-java.lang.String-) | Получает информацию о почтовом ящике |
| [getMailboxSize()](#getMailboxSize--) | Получает размер почтового ящика. |
| [getMailboxSize(String mailbox)](#getMailboxSize-java.lang.String-) | Получает размер почтового ящика |
| [getMailboxSizeEx(String folderUri)](#getMailboxSizeEx-java.lang.String-) | Получает размер почтового ящика. Обратите внимание, что эта операция выполняется рекурсивно для всех подпапок и может занять некоторое время |
| [getMailboxUri()](#getMailboxUri--) | Получает или задаёт URI почтового ящика. |
| [getMailboxes()](#getMailboxes--) | Выводит список почтовых ящиков, имеющих SMTP‑адреса. |
| [getMessageTrackingReport(GetMessageTrackingReportOptions options)](#getMessageTrackingReport-com.aspose.email.GetMessageTrackingReportOptions-) | Получает отчёт отслеживания сообщения |
| [getNotesFolderEventFilter()](#getNotesFolderEventFilter--) | Указывает типы событий для папки Заметки |
| [getNotificationTimeout()](#getNotificationTimeout--) | Определяет тайм‑аут для уведомлений сервера |
| [getNotificationsCheckInterval()](#getNotificationsCheckInterval--) | Определяет интервал проверки уведомлений |
| [getOutboxFolderEventFilter()](#getOutboxFolderEventFilter--) | Указывает типы событий для папки Исходящие |
| [getReconnectCount()](#getReconnectCount--) | Получает или задает количество попыток повторного подключения при разрывах соединения. |
| [getReturnClientRequestId()](#getReturnClientRequestId--) | Получает или задает флаг, указывающий, требуется ли клиенту, чтобы сервер возвращал идентификатор запроса. |
| [getRootFolderEventFilter()](#getRootFolderEventFilter--) | Указывает типы событий для корневой папки |
| [getSentItemsFolderEventFilter()](#getSentItemsFolderEventFilter--) | Указывает типы событий для папки Отправленные |
| [getServerTimeZoneIds()](#getServerTimeZoneIds--) | Метод GetServerTimeZoneIds возвращает информацию о идентификаторах часовых поясов, доступных на сервере Exchange. |
| [getServerTimeZoneIds(Iterable<String> timeZoneIds)](#getServerTimeZoneIds-java.lang.Iterable-java.lang.String--) | Метод GetServerTimeZoneIds возвращает информацию о идентификаторах часовых поясов, доступных на сервере Exchange. |
| [getServerTimeZoneIds(String[] timeZoneIds)](#getServerTimeZoneIds-java.lang.String...-) | Метод GetServerTimeZoneIds возвращает информацию о идентификаторах часовых поясов, доступных на сервере Exchange. |
| [getServerVersion()](#getServerVersion--) | Получает информацию о текущей версии MS Exchange. |
| [getTasksFolderEventFilter()](#getTasksFolderEventFilter--) | Указывает типы событий для папки Задачи |
| [getTimezoneId()](#getTimezoneId--) | Получает или задает идентификатор часового пояса |
| [getUMConfiguration()](#getUMConfiguration--) | Получает конфигурацию унифицированных сообщений |
| [getUseDateInLogFileName()](#getUseDateInLogFileName--) | Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| [getUseSlashAsFolderSeparator()](#getUseSlashAsFolderSeparator--) | Получает или задает значение, определяющее, используется ли символ '/' в качестве разделителя папок. |
| [getUserConfiguration(UserConfigurationName userConfigurationName)](#getUserConfiguration-com.aspose.email.UserConfigurationName-) | Получает указанную конфигурацию пользователя |
| [getVersionInfo()](#getVersionInfo--) | Возвращает информацию о версии сервера Exchange |
| [impersonateUser(int valueType, String value)](#impersonateUser-int-java.lang.String-) | Выполняет имитацию пользователя. |
| [listAppointments()](#listAppointments--) | Получает список встреч для папки календаря по умолчанию |
| [listAppointments(boolean recursive)](#listAppointments-boolean-) | Получает список встреч для папки календаря по умолчанию |
| [listAppointments(MailQuery query)](#listAppointments-com.aspose.email.MailQuery-) | Получает список встреч для папки календаря по умолчанию |
| [listAppointments(MailQuery query, boolean recursive)](#listAppointments-com.aspose.email.MailQuery-boolean-) | Получает список встреч для папки календаря по умолчанию |
| [listAppointments(String folderUri)](#listAppointments-java.lang.String-) | Получает список встреч для указанной папки календаря |
| [listAppointments(String folderUri, boolean recursive)](#listAppointments-java.lang.String-boolean-) | Получает список встреч для указанной папки календаря |
| [listAppointments(String folderUri, MailQuery query)](#listAppointments-java.lang.String-com.aspose.email.MailQuery-) | Получает список встреч для указанной папки календаря |
| [listAppointments(String folderUri, MailQuery query, boolean recursive)](#listAppointments-java.lang.String-com.aspose.email.MailQuery-boolean-) | Получает список встреч для указанной папки календаря |
| [listAppointmentsByPage(MailQuery query, int itemsPerPage)](#listAppointmentsByPage-com.aspose.email.MailQuery-int-) | Получает страницу с встречами для папки календаря |
| [listAppointmentsByPage(MailQuery query, int itemsPerPage, int itemOffset)](#listAppointmentsByPage-com.aspose.email.MailQuery-int-int-) | Получает страницу с встречами для папки календаря |
| [listAppointmentsByPage(int itemsPerPage)](#listAppointmentsByPage-int-) | Получает страницу с встречами для папки календаря |
| [listAppointmentsByPage(int itemsPerPage, int itemOffset)](#listAppointmentsByPage-int-int-) | Получает страницу с встречами для папки календаря |
| [listAppointmentsByPage(String folderUri, MailQuery query, int itemsPerPage)](#listAppointmentsByPage-java.lang.String-com.aspose.email.MailQuery-int-) | Получает страницу с встречами для указанной папки календаря |
| [listAppointmentsByPage(String folderUri, MailQuery query, int itemsPerPage, int itemOffset)](#listAppointmentsByPage-java.lang.String-com.aspose.email.MailQuery-int-int-) | Получает страницу с встречами для указанной папки календаря |
| [listAppointmentsByPage(String folderUri, int itemsPerPage)](#listAppointmentsByPage-java.lang.String-int-) | Получает страницу с встречами для указанной папки календаря |
| [listAppointmentsByPage(String folderUri, int itemsPerPage, int itemOffset)](#listAppointmentsByPage-java.lang.String-int-int-) | Получает страницу с встречами для указанной папки календаря |
| [listContacts(String folderUri)](#listContacts-java.lang.String-) | Выводит список контактов, находящихся в указанной папке на сервере |
| [listContacts(String folderUri, Iterable<PropertyDescriptor> mapiProperties)](#listContacts-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | Выводит список контактов, находящихся в указанной папке на сервере |
| [listDelegates(String mailbox)](#listDelegates-java.lang.String-) | Перечисляет пользователей, которым предоставлен доступ к указанному почтовому ящику. |
| [listDistributionLists()](#listDistributionLists--) | Вывести список приватных списков рассылки. |
| [listItems(String folder)](#listItems-java.lang.String-) | Получить список URI элементов в указанной папке |
| [listItems(String folder, MailQuery query)](#listItems-java.lang.String-com.aspose.email.MailQuery-) | Получить список URI элементов в указанной папке |
| [listItems(String folder, MailQuery query, boolean recursive)](#listItems-java.lang.String-com.aspose.email.MailQuery-boolean-) | Получить список URI элементов в указанной папке |
| [listItems(String mailbox, String folder)](#listItems-java.lang.String-java.lang.String-) | Получить список URI элементов в указанной папке |
| [listItems(String mailbox, String folder, MailQuery query)](#listItems-java.lang.String-java.lang.String-com.aspose.email.MailQuery-) | Получить список URI элементов в указанной папке |
| [listItems(String mailbox, String folder, MailQuery query, boolean recursive)](#listItems-java.lang.String-java.lang.String-com.aspose.email.MailQuery-boolean-) | Получить список URI элементов в указанной папке |
| [listMailboxes()](#listMailboxes--) | Перечисляет почтовые ящики. |
| [listMailboxes(String filter)](#listMailboxes-java.lang.String-) | Обратите внимание, этот переопределённый метод работает с Exchange Server 2013 и выше. |
| [listMessages()](#listMessages--) | Вывести сообщения в папке Входящие. |
| [listMessages(Iterable<String> iDs)](#listMessages-java.lang.Iterable-java.lang.String--) | Вывести сообщения в указанной папке. |
| [listMessages(String folder)](#listMessages-java.lang.String-) | Перечисляет сообщения. |
| [listMessages(String folder, boolean recursive)](#listMessages-java.lang.String-boolean-) | Вывести сообщения в указанной папке |
| [listMessages(String folder, MailQuery query)](#listMessages-java.lang.String-com.aspose.email.MailQuery-) | Вывести сообщения в указанной папке. |
| [listMessages(String folder, MailQuery query, boolean recursive)](#listMessages-java.lang.String-com.aspose.email.MailQuery-boolean-) | Вывести сообщения в указанной папке. |
| [listMessages(String folder, int maxNumberOfMessages)](#listMessages-java.lang.String-int-) | Перечисляет сообщения. |
| [listMessages(String folder, int maxNumberOfMessages, MailQuery query)](#listMessages-java.lang.String-int-com.aspose.email.MailQuery-) | Вывести сообщения в указанной папке. |
| [listMessages(String folder, int maxNumberOfMessages, MailQuery query, boolean recursive)](#listMessages-java.lang.String-int-com.aspose.email.MailQuery-boolean-) | Вывести сообщения в указанной папке. |
| [listMessages(String mailbox, String folder, boolean recursive)](#listMessages-java.lang.String-java.lang.String-boolean-) | Вывести сообщения в указанной папке |
| [listMessages(String mailbox, String folder, MailQuery query)](#listMessages-java.lang.String-java.lang.String-com.aspose.email.MailQuery-) | Вывести сообщения в указанной папке. |
| [listMessagesByMaxNumberOfMessages(String folder, int maxNumberOfMessages)](#listMessagesByMaxNumberOfMessages-java.lang.String-int-) | Перечисляет сообщения. |
| [listMessagesByOption(String folder, int options)](#listMessagesByOption-java.lang.String-int-) | Перечисляет сообщения. |
| [listMessagesByOption(String folder, int maxNumberOfMessages, int options)](#listMessagesByOption-java.lang.String-int-int-) | Перечисляет сообщения. |
| [listMessagesByPage(String folder, MailQuery query, int itemsPerPage)](#listMessagesByPage-java.lang.String-com.aspose.email.MailQuery-int-) | Вывести сообщения в указанной папке. |
| [listMessagesByPage(String folder, MailQuery query, int itemsPerPage, int offset)](#listMessagesByPage-java.lang.String-com.aspose.email.MailQuery-int-int-) | Вывести сообщения в указанной папке. |
| [listMessagesByPage(String folder, PageInfo pageInfo)](#listMessagesByPage-java.lang.String-com.aspose.email.PageInfo-) | Вывести сообщения в указанной папке. |
| [listMessagesByPage(String folder, PageInfo pageInfo, int options)](#listMessagesByPage-java.lang.String-com.aspose.email.PageInfo-int-) | Вывести сообщения в указанной папке. |
| [listMessagesByPage(String folder, int itemsPerPage)](#listMessagesByPage-java.lang.String-int-) | Вывести сообщения в указанной папке. |
| [listMessagesByPage(String folder, int itemsPerPage, int offset)](#listMessagesByPage-java.lang.String-int-int-) | Вывести сообщения в указанной папке. |
| [listMessagesByPage(String folder, int itemsPerPage, int pageOffset, int options)](#listMessagesByPage-java.lang.String-int-int-int-) | Вывести сообщения в указанной папке. |
| [listMessagesByPropertyDescriptor(String folder, int options, Iterable<PropertyDescriptor> extendedProperties)](#listMessagesByPropertyDescriptor-java.lang.String-int-java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | Вывести сообщения в указанной папке |
| [listMessagesFromPublicFolder(ExchangeFolderInfo folder)](#listMessagesFromPublicFolder-com.aspose.email.ExchangeFolderInfo-) | Получить коллекцию сообщений из публичной папки |
| [listMessagesFromPublicFolder(String folderUri)](#listMessagesFromPublicFolder-java.lang.String-) | Получить коллекцию сообщений из публичной папки |
| [listPublicFolders()](#listPublicFolders--) | Получает коллекцию публичных папок из корневой публичной папки |
| [listSubFolders(ExchangeFolderInfo parentFolder)](#listSubFolders-com.aspose.email.ExchangeFolderInfo-) | Получает коллекцию дочерних публичных папок из родительской |
| [listSubFolders(String parentFolderUri)](#listSubFolders-java.lang.String-) | Получает коллекцию дочерних папок из родительской |
| [listSubFolders(String mailbox, String parentFolderUri)](#listSubFolders-java.lang.String-java.lang.String-) | Получает коллекцию дочерних папок из родительской |
| [listSubFoldersByPage(String parentFolderUri, PageInfo page)](#listSubFoldersByPage-java.lang.String-com.aspose.email.PageInfo-) | Ищет указанную папку в заданной родительской папке с постраничным выводом. Метод поддерживает постраничный вывод. |
| [listSubFoldersByPage(String parentFolderUri, int itemsPerPage)](#listSubFoldersByPage-java.lang.String-int-) | Ищет указанную папку в заданной родительской папке с постраничным выводом. Метод поддерживает постраничный вывод. |
| [listSubFoldersByPage(String parentFolderUri, int itemsPerPage, int pageOffset)](#listSubFoldersByPage-java.lang.String-int-int-) | Ищет указанную папку в заданной родительской папке с постраничным выводом. Метод поддерживает постраничный вывод. |
| [listTasks()](#listTasks--) | Получает списки задач Exchange для папки по умолчанию. |
| [listTasks(String folder)](#listTasks-java.lang.String-) | Получает списки задач Exchange. |
| [listTasks(String folder, MailQuery query)](#listTasks-java.lang.String-com.aspose.email.MailQuery-) | Получает списки задач Exchange. |
| [listTasks(String folder, int maxNumberOfItems)](#listTasks-java.lang.String-int-) | Получает списки задач Exchange. |
| [listTasks(String folder, int maxNumberOfItems, MailQuery query)](#listTasks-java.lang.String-int-com.aspose.email.MailQuery-) | Получает списки задач Exchange. |
| [listTasks(String folder, int maxNumberOfItems, MailQuery query, boolean recursive)](#listTasks-java.lang.String-int-com.aspose.email.MailQuery-boolean-) | Получает списки задач Exchange. |
| [loadContactPhoto(ContactPhoto photo)](#loadContactPhoto-com.aspose.email.ContactPhoto-) | Загружает двоичные данные фотографии контакта |
| [mailDisablePublicFolder(String folderUri)](#mailDisablePublicFolder-java.lang.String-) | Отключить почту в публичной папке |
| [mailEnablePublicFolder(String folderUri)](#mailEnablePublicFolder-java.lang.String-) | Включить почту в публичной папке |
| [markAllItems(boolean read, boolean suppressReadReceipts, Iterable<String> folderIds)](#markAllItems-boolean-boolean-java.lang.Iterable-java.lang.String--) | Помечает все элементы в указанных папках. |
| [markAllItems(boolean read, boolean suppressReadReceipts, String[] folderIds)](#markAllItems-boolean-boolean-java.lang.String...-) | Помечает все элементы в указанных папках. |
| [markAllItems(boolean read, String[] folderIds)](#markAllItems-boolean-java.lang.String...-) | Помечает все элементы в указанных папках. |
| [markAllItemsAsRead()](#markAllItemsAsRead--) | Помечает все элементы во входящей папке как прочитанные без подтверждений. |
| [markAllItemsAsRead(Iterable<String> folderIds)](#markAllItemsAsRead-java.lang.Iterable-java.lang.String--) | Помечает все элементы в указанных папках как прочитанные без подтверждений. |
| [markAllItemsAsRead(String[] folderIds)](#markAllItemsAsRead-java.lang.String...-) | Помечает все элементы в указанных папках как прочитанные без подтверждений. |
| [markAllItemsAsUnread()](#markAllItemsAsUnread--) | Помечает все элементы во входящей папке как непрочитанные. |
| [markAllItemsAsUnread(Iterable<String> folderIds)](#markAllItemsAsUnread-java.lang.Iterable-java.lang.String--) | Помечает все элементы в указанных папках как непрочитанные. |
| [markAllItemsAsUnread(String[] folderIds)](#markAllItemsAsUnread-java.lang.String...-) | Помечает все элементы в указанных папках как непрочитанные. |
| [markAsJunk(boolean isJunk, boolean moveItem, Iterable<String> messageUriEn)](#markAsJunk-boolean-boolean-java.lang.Iterable-java.lang.String--) | Метод **MarkAsJunk** перемещает сообщения электронной почты в папку спама и блокирует отправителя сообщения. |
| [markAsJunk(boolean isJunk, boolean moveItem, Iterable<String> messageUriEn, String[][] movedMessageIds, String[][] failedMessageIds, String[][] errorMessages)](#markAsJunk-boolean-boolean-java.lang.Iterable-java.lang.String--java.lang.String-----java.lang.String-----java.lang.String-----) | Метод **MarkAsJunk** перемещает сообщения электронной почты в папку спама и блокирует отправителя сообщения. |
| [markAsJunk(boolean isJunk, boolean moveItem, String[] messageUriEn)](#markAsJunk-boolean-boolean-java.lang.String...-) | Метод **MarkAsJunk** перемещает сообщения электронной почты в папку спама и блокирует отправителя сообщения. |
| [markAsJunk(boolean isJunk, Iterable<String> messageUriEn)](#markAsJunk-boolean-java.lang.Iterable-java.lang.String--) | Метод **MarkAsJunk** перемещает сообщения электронной почты в папку спама и блокирует отправителя сообщения. |
| [markAsJunk(boolean isJunk, String[] messageUriEn)](#markAsJunk-boolean-java.lang.String...-) | Метод **MarkAsJunk** перемещает сообщения электронной почты в папку спама и блокирует отправителя сообщения. |
| [moveConversationItems(String conversationId, String destinationFolderId)](#moveConversationItems-java.lang.String-java.lang.String-) | Перемещает элементы беседы в указанную целевую папку |
| [moveConversationItems(String conversationId, String contextFolderId, String destinationFolderId)](#moveConversationItems-java.lang.String-java.lang.String-java.lang.String-) | Перемещает элементы беседы, находящиеся в указанной папке, в указанную целевую папку |
| [moveItem(String itemUri, String destinationFolderUri)](#moveItem-java.lang.String-java.lang.String-) | Перемещает элемент в указанную папку |
| [playOnPhone(String messageId, String dialString)](#playOnPhone-java.lang.String-java.lang.String-) | Операция **PlayOnPhone** инициирует исходящий звонок и воспроизводит сообщение по телефону. |
| [removeHeader(String name)](#removeHeader-java.lang.String-) | Удалить WebHeader из WebHeaderCollection в запросе EWS. |
| [reply(MailMessage message, ExchangeMessageInfo referencedMessage)](#reply-com.aspose.email.MailMessage-com.aspose.email.ExchangeMessageInfo-) | Ответить на сообщение отправителя. |
| [reply(MailMessage message, String referencedUri)](#reply-com.aspose.email.MailMessage-java.lang.String-) | Ответить на сообщение отправителя. |
| [replyAll(MailMessage message, ExchangeMessageInfo referencedMessage)](#replyAll-com.aspose.email.MailMessage-com.aspose.email.ExchangeMessageInfo-) | Ответить отправителю и всем получателям сообщения. |
| [resetImpersonation()](#resetImpersonation--) | Выполняет сброс имперсонации. |
| [resetSubscription()](#resetSubscription--) | Сбросить все подписки |
| [resolveContact(String unresolvedEntry)](#resolveContact-java.lang.String-) | Разрешает неоднозначные имена почтовых ящиков. |
| [resolveContacts(String unresolvedEntry)](#resolveContacts-java.lang.String-) | Разрешает неоднозначные отображаемые имена почтовых ящиков. |
| [resolveContacts(String unresolvedEntry, int options)](#resolveContacts-java.lang.String-int-) | Разрешает неоднозначные адреса электронной почты и отображаемые имена. Примечание: максимальное количество возвращаемых контактов — 100. |
| [restore(PersonalStorage pst, RestoreSettings settings)](#restore-com.aspose.email.PersonalStorage-com.aspose.email.RestoreSettings-) | Восстанавливает указанные папки Exchange из заданного личного хранилища. |
| [saveMessage(String messageUri, OutputStream stream)](#saveMessage-java.lang.String-java.io.OutputStream-) | Сохраняет сообщение. |
| [saveMessage(String messageUri, String path)](#saveMessage-java.lang.String-java.lang.String-) | Сохраняет сообщение. |
| [saveMessageInternal(String messageUri, System.IO.Stream stream)](#saveMessageInternal-java.lang.String-com.aspose.ms.System.IO.Stream-) |  |
| [send(MailMessage message)](#send-com.aspose.email.MailMessage-) | Отправляет указанное сообщение. |
| [send(MailMessage message, FollowUpOptions messageOptions)](#send-com.aspose.email.MailMessage-com.aspose.email.FollowUpOptions-) | Отправляет сообщение. |
| [send(String from, String to, String subject, String body)](#send-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | Отправляет указанное сообщение |
| [setCalendarFolderEventFilter(int value)](#setCalendarFolderEventFilter-int-) | Указывает типы событий для папки календаря |
| [setContactsFolderEventFilter(int value)](#setContactsFolderEventFilter-int-) | Указывает типы событий для папки Контакты |
| [setConversationReadState(String conversationId, boolean isRead)](#setConversationReadState-java.lang.String-boolean-) | Устанавливает состояние прочтения элементов беседы в указанное значение |
| [setConversationReadState(String conversationId, String contextFolderId, boolean isRead)](#setConversationReadState-java.lang.String-java.lang.String-boolean-) | Устанавливает состояние прочтения элементов беседы, находящихся в указанной папке, в указанное значение |
| [setCurrentCalendarFolderUri(String value)](#setCurrentCalendarFolderUri-java.lang.String-) | Получает или задаёт URI текущей папки календаря |
| [setDeletedItemsFolderEventFilter(int value)](#setDeletedItemsFolderEventFilter-int-) | Указывает типы событий для папки Удалённые элементы |
| [setDraftsFolderEventFilter(int value)](#setDraftsFolderEventFilter-int-) | Указывает типы событий для папки Черновики |
| [setEnableDecompression(boolean value)](#setEnableDecompression-boolean-) | Получает или задаёт значение, указывающее, включено ли распаковывание |
| [setInboxFolderEventFilter(int value)](#setInboxFolderEventFilter-int-) | Указывает типы событий для папки Входящие |
| [setJournalFolderEventFilter(int value)](#setJournalFolderEventFilter-int-) | Указывает типы событий для папки Журнал |
| [setLogFileName(String value)](#setLogFileName-java.lang.String-) | Получает или задает имя файла журнала. |
| [setMailboxUri(String value)](#setMailboxUri-java.lang.String-) | Получает или задаёт URI почтового ящика. |
| [setNotesFolderEventFilter(int value)](#setNotesFolderEventFilter-int-) | Указывает типы событий для папки Заметки |
| [setNotificationTimeout(int value)](#setNotificationTimeout-int-) | Определяет тайм‑аут для уведомлений сервера |
| [setNotificationsCheckInterval(int value)](#setNotificationsCheckInterval-int-) | Определяет интервал проверки уведомлений |
| [setOutboxFolderEventFilter(int value)](#setOutboxFolderEventFilter-int-) | Указывает типы событий для папки Исходящие |
| [setReadFlag(String messageUri)](#setReadFlag-java.lang.String-) | Устанавливает флаг прочтения. |
| [setReadFlag(String messageUri, boolean isRead)](#setReadFlag-java.lang.String-boolean-) | Помечает указанное сообщение как прочитанное. |
| [setReconnectCount(int value)](#setReconnectCount-int-) | Получает или задает количество попыток повторного подключения при разрывах соединения. |
| [setReturnClientRequestId(boolean value)](#setReturnClientRequestId-boolean-) | Получает или задает флаг, указывающий, требуется ли клиенту, чтобы сервер возвращал идентификатор запроса. |
| [setRootFolderEventFilter(int value)](#setRootFolderEventFilter-int-) | Указывает типы событий для корневой папки |
| [setSentItemsFolderEventFilter(int value)](#setSentItemsFolderEventFilter-int-) | Указывает типы событий для папки Отправленные |
| [setTasksFolderEventFilter(int value)](#setTasksFolderEventFilter-int-) | Указывает типы событий для папки Задачи |
| [setTimezoneId(String value)](#setTimezoneId-java.lang.String-) | Получает или задает идентификатор часового пояса |
| [setUseDateInLogFileName(boolean value)](#setUseDateInLogFileName-boolean-) | Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| [setUseSlashAsFolderSeparator(boolean value)](#setUseSlashAsFolderSeparator-boolean-) | Получает или задает значение, определяющее, используется ли символ '/' в качестве разделителя папок. |
| [syncFolder(SyncState syncState)](#syncFolder-com.aspose.email.SyncState-) | Получает изменения элементов в указанной папке. |
| [syncFolder(String folderUri)](#syncFolder-java.lang.String-) | Получает изменения элементов и подпапок в указанной папке. |
| [syncFolder(String folderUri, int syncType)](#syncFolder-java.lang.String-int-) | Получает изменения элементов и подпапок в указанной папке. |
| [syncFolder(String folderUri, String syncState)](#syncFolder-java.lang.String-java.lang.String-) | Получает изменения элементов в указанной папке. |
| [syncFolder(String folderUri, String syncState, Iterable<String> ignoreList)](#syncFolder-java.lang.String-java.lang.String-java.lang.Iterable-java.lang.String--) | Получает изменения элементов в указанной папке. |
| [updateAppointment(Appointment appointment)](#updateAppointment-com.aspose.email.Appointment-) | Обновляет встречу. |
| [updateAppointment(Appointment appointment, String folderUri)](#updateAppointment-com.aspose.email.Appointment-java.lang.String-) | Обновляет встречу. |
| [updateAppointment(MapiCalendar appointment)](#updateAppointment-com.aspose.email.MapiCalendar-) | Обновляет встречу. |
| [updateAppointment(MapiCalendar appointment, String folderUri)](#updateAppointment-com.aspose.email.MapiCalendar-java.lang.String-) | Обновляет встречу. |
| [updateContact(Contact contact)](#updateContact-com.aspose.email.Contact-) | Обновляет элемент контакта в хранилище Exchange. |
| [updateContact(MapiContact contact)](#updateContact-com.aspose.email.MapiContact-) | Обновляет элемент контакта в хранилище Exchange. |
| [updateDelegate(ExchangeDelegateUser delegateUser, String mailbox)](#updateDelegate-com.aspose.email.ExchangeDelegateUser-java.lang.String-) | Обновляет настройки делегата, которому предоставлен доступ к указанному почтовому ящику. |
| [updateDelegates(ExchangeDelegateUserCollection delegateUsers, String mailbox)](#updateDelegates-com.aspose.email.ExchangeDelegateUserCollection-java.lang.String-) | Обновляет настройки делегатов, которым предоставлен доступ к указанному почтовому ящику. |
| [updateInboxRule(InboxRule rule)](#updateInboxRule-com.aspose.email.InboxRule-) | Обновляет указанное правило входящих |
| [updateInboxRule(InboxRule rule, String mailbox)](#updateInboxRule-com.aspose.email.InboxRule-java.lang.String-) | Обновляет указанное правило входящих |
| [updateItems(ExchangeStreamedItem[] items, String parentFolderUri)](#updateItems-com.aspose.email.ExchangeStreamedItem---java.lang.String-) | Обновляет указанные элементы в почтовом ящике |
| [updateNote(MapiNote note)](#updateNote-com.aspose.email.MapiNote-) | Обновляет указанную заметку. |
| [updateNote(String uri, MapiNote note)](#updateNote-java.lang.String-com.aspose.email.MapiNote-) | Обновляет указанную заметку. |
| [updateNote(String uri, MapiNote note, Iterable<PropertyDescriptor> additionalProperties)](#updateNote-java.lang.String-com.aspose.email.MapiNote-java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | Обновляет указанную заметку. |
| [updateSubscription()](#updateSubscription--) | Обновляет подписки |
| [updateTask(ExchangeTask task)](#updateTask-com.aspose.email.ExchangeTask-) | Обновляет указанную задачу. |
| [updateTask(ExchangeTask task, int options)](#updateTask-com.aspose.email.ExchangeTask-int-) | Обновляет указанную задачу. |
| [updateTask(MapiTask task)](#updateTask-com.aspose.email.MapiTask-) | Обновляет указанную задачу. |
| [updateTask(String uri, MapiTask task)](#updateTask-java.lang.String-com.aspose.email.MapiTask-) | Обновляет указанную задачу. |
| [updateTask(String uri, MapiTask task, Iterable<PropertyDescriptor> additionalProperties)](#updateTask-java.lang.String-com.aspose.email.MapiTask-java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | Обновляет указанную задачу. |
| [updateUserConfiguration(UserConfiguration userConfiguration)](#updateUserConfiguration-com.aspose.email.UserConfiguration-) | Обновляет указанную конфигурацию пользователя |
### addHeader(String name, String value) {#addHeader-java.lang.String-java.lang.String-}
```
public abstract void addHeader(String name, String value)
```


Добавляет имя и значение в WebHeaderCollection в запросе EWS.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя заголовка |
| value | java.lang.String | Значение заголовка |

### addToDistributionList(ExchangeDistributionList distributionList, MailAddressCollection members) {#addToDistributionList-com.aspose.email.ExchangeDistributionList-com.aspose.email.MailAddressCollection-}
```
public abstract void addToDistributionList(ExchangeDistributionList distributionList, MailAddressCollection members)
```


Добавляет участников в список рассылки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| distributionList | [ExchangeDistributionList](../../com.aspose.email/exchangedistributionlist) | Список [ExchangeDistributionList](../../com.aspose.email/exchangedistributionlist), содержащий информацию о списке рассылки для обновления. |
| members | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | Коллекция [MailAddressCollection](../../com.aspose.email/mailaddresscollection), содержащая почтовые адреса для добавления. |

### appendMapiMessages(String folderUri, Iterable<MapiMessage> messages) {#appendMapiMessages-java.lang.String-java.lang.Iterable-com.aspose.email.MapiMessage--}
```
public abstract String[] appendMapiMessages(String folderUri, Iterable<MapiMessage> messages)
```


Загружает сообщения MAPI в указанный каталог

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | URI папки, в которую загружается сообщение |
| messages | java.lang.Iterable<com.aspose.email.MapiMessage> | Сообщения для загрузки |

**Returns:**
java.lang.String[] - Список URI созданных сообщений
### appendMessage(MailMessage message) {#appendMessage-com.aspose.email.MailMessage-}
```
public abstract String appendMessage(MailMessage message)
```


Загружает почтовое сообщение в папку Входящие

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение для загрузки |

**Returns:**
java.lang.String - URI созданного сообщения
### appendMessage(MapiMessage mapiMessage) {#appendMessage-com.aspose.email.MapiMessage-}
```
public abstract String appendMessage(MapiMessage mapiMessage)
```


Загружает почтовое сообщение в указанный каталог

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| mapiMessage | [MapiMessage](../../com.aspose.email/mapimessage) | Сообщение для загрузки |

**Returns:**
java.lang.String - URI созданного сообщения
### appendMessage(MapiMessage mapiMessage, boolean markAsSent) {#appendMessage-com.aspose.email.MapiMessage-boolean-}
```
public abstract String appendMessage(MapiMessage mapiMessage, boolean markAsSent)
```


Загружает почтовое сообщение в указанный каталог

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| mapiMessage | [MapiMessage](../../com.aspose.email/mapimessage) | Сообщение для загрузки |
| markAsSent | boolean | Значение, указывающее, должно ли сообщение быть добавлено как отправленное или как черновик. |

**Returns:**
java.lang.String - URI созданного сообщения
### appendMessage(String folderUri, MailMessage message) {#appendMessage-java.lang.String-com.aspose.email.MailMessage-}
```
public abstract String appendMessage(String folderUri, MailMessage message)
```


Загружает почтовое сообщение в указанный каталог

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | URI папки, в которую загружается сообщение |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение для загрузки |

**Returns:**
java.lang.String - URI созданного сообщения
### appendMessage(String folder, MapiMessage mapiMessage, boolean markAsSent) {#appendMessage-java.lang.String-com.aspose.email.MapiMessage-boolean-}
```
public abstract String appendMessage(String folder, MapiMessage mapiMessage, boolean markAsSent)
```


Загружает почтовое сообщение в указанный каталог

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка, в которую загружается сообщение |
| mapiMessage | [MapiMessage](../../com.aspose.email/mapimessage) | Сообщение для загрузки |
| markAsSent | boolean | Значение, указывающее, должно ли сообщение быть добавлено как отправленное или как черновик. |

**Returns:**
java.lang.String - URI созданного сообщения
### appendMessages(MailMessage[] messages) {#appendMessages-com.aspose.email.MailMessage...-}
```
public abstract String[] appendMessages(MailMessage[] messages)
```


Загружает почтовое сообщение в указанный каталог

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messages | [MailMessage\[\]](../../com.aspose.email/mailmessage) | Сообщения для загрузки |

**Returns:**
java.lang.String[] - Список URI созданных сообщений
### appendMessages(Iterable<MailMessage> messages) {#appendMessages-java.lang.Iterable-com.aspose.email.MailMessage--}
```
public abstract String[] appendMessages(Iterable<MailMessage> messages)
```


Загружает почтовое сообщение в указанный каталог

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messages | java.lang.Iterable<com.aspose.email.MailMessage> | Сообщения для загрузки |

**Returns:**
java.lang.String[] - Список URI созданных сообщений
### appendMessages(String folderUri, MailMessage[] messages) {#appendMessages-java.lang.String-com.aspose.email.MailMessage...-}
```
public abstract String[] appendMessages(String folderUri, MailMessage[] messages)
```


Загружает почтовое сообщение в указанный каталог

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | URI папки, в которую загружается сообщение |
| messages | [MailMessage\[\]](../../com.aspose.email/mailmessage) | Сообщения для загрузки |

**Returns:**
java.lang.String[] - Список URI созданных сообщений
### appendMessages(String folderUri, Iterable<MailMessage> messages) {#appendMessages-java.lang.String-java.lang.Iterable-com.aspose.email.MailMessage--}
```
public abstract String[] appendMessages(String folderUri, Iterable<MailMessage> messages)
```


Загружает почтовое сообщение в указанный каталог

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | URI папки, в которую загружается сообщение |
| messages | java.lang.Iterable<com.aspose.email.MailMessage> | Сообщения для загрузки |

**Returns:**
java.lang.String[] - Список URI созданных сообщений
### archiveItem(String sourceFolderUri, Appointment appointment) {#archiveItem-java.lang.String-com.aspose.email.Appointment-}
```
public abstract void archiveItem(String sourceFolderUri, Appointment appointment)
```


Операция ArchiveItem перемещает элемент в архивный почтовый ящик пользователя.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sourceFolderUri | java.lang.String |  |
| appointment | [Appointment](../../com.aspose.email/appointment) | Элемент, который будет заархивирован |

### archiveItem(String sourceFolderUri, ExchangeTask task) {#archiveItem-java.lang.String-com.aspose.email.ExchangeTask-}
```
public abstract void archiveItem(String sourceFolderUri, ExchangeTask task)
```


Операция ArchiveItem перемещает элемент в архивный почтовый ящик пользователя.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sourceFolderUri | java.lang.String |  |
| task | [ExchangeTask](../../com.aspose.email/exchangetask) | Элемент, который будет заархивирован |

### archiveItem(String sourceFolderUri, MapiMessageItemBase item) {#archiveItem-java.lang.String-com.aspose.email.MapiMessageItemBase-}
```
public abstract void archiveItem(String sourceFolderUri, MapiMessageItemBase item)
```


Операция ArchiveItem перемещает элемент в архивный почтовый ящик пользователя.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sourceFolderUri | java.lang.String |  |
| item | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | Элемент, который будет заархивирован |

### archiveItem(String sourceFolderUri, String uniqueId) {#archiveItem-java.lang.String-java.lang.String-}
```
public abstract void archiveItem(String sourceFolderUri, String uniqueId)
```


Операция ArchiveItem перемещает элемент в архивный почтовый ящик пользователя.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sourceFolderUri | java.lang.String |  |
| uniqueId | java.lang.String | Идентификатор элемента |

### backup(ExchangeFolderInfoCollection folders, OutputStream stream, int options) {#backup-com.aspose.email.ExchangeFolderInfoCollection-java.io.OutputStream-int-}
```
public abstract void backup(ExchangeFolderInfoCollection folders, OutputStream stream, int options)
```


Создаёт резервные копии содержимого указанных папок

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folders | [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) | Папки для резервного копирования |
| stream | java.io.OutputStream | Поток для записи |
| options | int | Параметры резервного копирования |

### backup(ExchangeFolderInfoCollection folders, String fileName, int options) {#backup-com.aspose.email.ExchangeFolderInfoCollection-java.lang.String-int-}
```
public abstract void backup(ExchangeFolderInfoCollection folders, String fileName, int options)
```


Создаёт резервные копии содержимого указанных папок

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folders | [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) | Папки для резервного копирования |
| fileName | java.lang.String | Путь к файлу персонального хранилища |
| options | int | Параметры резервного копирования |

### cancelAppointment(Appointment appointment) {#cancelAppointment-com.aspose.email.Appointment-}
```
public abstract void cancelAppointment(Appointment appointment)
```


Отменяет встречу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| appointment | [Appointment](../../com.aspose.email/appointment) | Календарное событие. |

### cancelAppointment(Appointment appointment, String folderUri) {#cancelAppointment-com.aspose.email.Appointment-java.lang.String-}
```
public abstract void cancelAppointment(Appointment appointment, String folderUri)
```


Отменяет встречу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| appointment | [Appointment](../../com.aspose.email/appointment) | Календарное событие. |
| folderUri | java.lang.String | URI родительской папки встреч. |

### cancelAppointment(MapiCalendar appointment) {#cancelAppointment-com.aspose.email.MapiCalendar-}
```
public abstract void cancelAppointment(MapiCalendar appointment)
```


Отменяет встречу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| appointment | [MapiCalendar](../../com.aspose.email/mapicalendar) | Календарное событие. |

### cancelAppointment(MapiCalendar appointment, String folderUri) {#cancelAppointment-com.aspose.email.MapiCalendar-java.lang.String-}
```
public abstract void cancelAppointment(MapiCalendar appointment, String folderUri)
```


Отменяет встречу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| appointment | [MapiCalendar](../../com.aspose.email/mapicalendar) | Календарное событие. |
| folderUri | java.lang.String | URI родительской папки встреч. |

### cancelAppointment(String uniqueId) {#cancelAppointment-java.lang.String-}
```
public abstract void cancelAppointment(String uniqueId)
```


Отменяет существующее собрание в календаре организатора

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор |

### cancelAppointment(String uniqueId, String folderUri) {#cancelAppointment-java.lang.String-java.lang.String-}
```
public abstract void cancelAppointment(String uniqueId, String folderUri)
```


Отменяет существующее собрание в календаре организатора

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор |
| folderUri | java.lang.String | URI родительской папки встреч. |

### checkUserAvailability(System.Collections.Specialized.StringCollection users, DateRange timeWindow) {#checkUserAvailability-com.aspose.ms.System.Collections.Specialized.StringCollection-com.aspose.email.DateRange-}
```
public abstract ExchangeUserAvailabilityCollection checkUserAvailability(System.Collections.Specialized.StringCollection users, DateRange timeWindow)
```


Проверяет доступность пользователей в указанном временном интервале.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| пользователи | com.aspose.ms.System.Collections.Specialized.StringCollection | SMTP-адреса пользователей. |
| timeWindow | [DateRange](../../com.aspose.email/daterange) | Период времени для доступности запрашиваемого пользователя. |

**Returns:**
[ExchangeUserAvailabilityCollection](../../com.aspose.email/exchangeuseravailabilitycollection) - [ExchangeUserAvailabilityCollection](../../com.aspose.email/exchangeuseravailabilitycollection) containing the users availability informaiton.
### checkUserAvailability(String user, DateRange timeWindow) {#checkUserAvailability-java.lang.String-com.aspose.email.DateRange-}
```
public abstract ExchangeUserAvailability checkUserAvailability(String user, DateRange timeWindow)
```


Проверяет доступность пользователя в указанном временном интервале.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| пользователь | java.lang.String | SMTP-адрес пользователя. |
| timeWindow | [DateRange](../../com.aspose.email/daterange) | Период времени для доступности запрашиваемого пользователя. |

**Returns:**
[ExchangeUserAvailability](../../com.aspose.email/exchangeuseravailability) - [ExchangeUserAvailability](../../com.aspose.email/exchangeuseravailability) containing user availability information.
### closeAccess(ExchangeDelegateUser delegateUser, String mailbox) {#closeAccess-com.aspose.email.ExchangeDelegateUser-java.lang.String-}
```
public abstract void closeAccess(ExchangeDelegateUser delegateUser, String mailbox)
```


Закрывает доступ к указанному почтовому ящику для указанного пользователя.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| delegateUser | [ExchangeDelegateUser](../../com.aspose.email/exchangedelegateuser) | Пользователь‑делегат. |
| почтовый ящик | java.lang.String | Почтовый ящик. |

### closeAccess(ExchangeDelegateUserCollection delegateUsers, String mailbox) {#closeAccess-com.aspose.email.ExchangeDelegateUserCollection-java.lang.String-}
```
public abstract void closeAccess(ExchangeDelegateUserCollection delegateUsers, String mailbox)
```


Закрывает доступ к указанному почтовому ящику для указанного пользователя.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| delegateUsers | [ExchangeDelegateUserCollection](../../com.aspose.email/exchangedelegateusercollection) | Пользователи‑делегаты. |
| почтовый ящик | java.lang.String | Почтовый ящик. |

### closeAccess(ExchangeFolderUserInfo userInfo, String mailbox) {#closeAccess-com.aspose.email.ExchangeFolderUserInfo-java.lang.String-}
```
public abstract void closeAccess(ExchangeFolderUserInfo userInfo, String mailbox)
```


Закрывает доступ к указанному почтовому ящику для указанного пользователя.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| userInfo | [ExchangeFolderUserInfo](../../com.aspose.email/exchangefolderuserinfo) | Информация о пользователе. |
| почтовый ящик | java.lang.String | Почтовый ящик. |

### closeAccess(String delegateSmtpAddress, String mailbox) {#closeAccess-java.lang.String-java.lang.String-}
```
public abstract void closeAccess(String delegateSmtpAddress, String mailbox)
```


Закрывает доступ к указанному почтовому ящику для указанного пользователя.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| delegateSmtpAddress | java.lang.String | Основной SMTP-адрес делегатного пользователя. |
| почтовый ящик | java.lang.String | Почтовый ящик. |

### copyConversationItems(String conversationId, String destinationFolderId) {#copyConversationItems-java.lang.String-java.lang.String-}
```
public abstract void copyConversationItems(String conversationId, String destinationFolderId)
```


Копирует элементы разговора в указанный целевой каталог

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| conversationId | java.lang.String | Идентификатор беседы для копирования |
| destinationFolderId | java.lang.String | Идентификатор папки, в которую копировать элементы |

### copyConversationItems(String conversationId, String contextFolderId, String destinationFolderId) {#copyConversationItems-java.lang.String-java.lang.String-java.lang.String-}
```
public abstract void copyConversationItems(String conversationId, String contextFolderId, String destinationFolderId)
```


Копирует элементы разговора, находящиеся в указанной папке, в указанный целевой каталог

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| conversationId | java.lang.String | Идентификатор беседы для копирования |
| contextFolderId | java.lang.String | Идентификатор папки, в которой находятся элементы беседы. Примечание: если он установлен в null (или пустой), все элементы беседы будут скопированы |
| destinationFolderId | java.lang.String | Идентификатор папки, в которую копировать элементы |

### copyItem(String itemUri, String destinationFolderUri) {#copyItem-java.lang.String-java.lang.String-}
```
public abstract String copyItem(String itemUri, String destinationFolderUri)
```


Копирует элемент в указанный каталог

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| itemUri | java.lang.String | URI элемента |
| destinationFolderUri | java.lang.String | URI целевой папки |

**Returns:**
java.lang.String - uri скопированного сообщения
### createAppointment(Appointment appointment) {#createAppointment-com.aspose.email.Appointment-}
```
public abstract String createAppointment(Appointment appointment)
```


Создаёт встречу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| appointment | [Appointment](../../com.aspose.email/appointment) | Календарное событие. |

**Returns:**
java.lang.String - Возвращает UID встречи
### createAppointment(Appointment appointment, String folderUri) {#createAppointment-com.aspose.email.Appointment-java.lang.String-}
```
public abstract String createAppointment(Appointment appointment, String folderUri)
```


Создаёт встречу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| appointment | [Appointment](../../com.aspose.email/appointment) | Календарное событие. |
| folderUri | java.lang.String | URI родительской папки встреч. |

**Returns:**
java.lang.String - Возвращает UID встречи
### createAppointment(MapiCalendar appointment, String folderUri, boolean suppressInvitations) {#createAppointment-com.aspose.email.MapiCalendar-java.lang.String-boolean-}
```
public abstract String createAppointment(MapiCalendar appointment, String folderUri, boolean suppressInvitations)
```


Создаёт встречу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| appointment | [MapiCalendar](../../com.aspose.email/mapicalendar) | Календарное событие. |
| folderUri | java.lang.String | URI родительской папки встреч. |
| suppressInvitations | boolean | Если true, приглашения не будут отправлены участникам. |

**Returns:**
java.lang.String - Возвращает PidLidGlobalObjectId в виде строки base64
### createCalendarSharingInvitationMessage(String recipient) {#createCalendarSharingInvitationMessage-java.lang.String-}
```
public abstract MapiMessage createCalendarSharingInvitationMessage(String recipient)
```


Создаёт сообщение‑приглашение для совместного использования календаря.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| recipient | java.lang.String | Адрес получателя. |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - A [MapiMessage](../../com.aspose.email/mapimessage) that represents sharing invitation message.
### createContact(Contact contact) {#createContact-com.aspose.email.Contact-}
```
public abstract String createContact(Contact contact)
```


Создаёт элемент контакта в хранилище Exchange.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contact | [Contact](../../com.aspose.email/contact) | Элемент контакта |

**Returns:**
java.lang.String - Uri контакта
### createContact(String folderUri, Contact contact) {#createContact-java.lang.String-com.aspose.email.Contact-}
```
public abstract String createContact(String folderUri, Contact contact)
```


Создаёт элемент контакта в указанной папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | Uri папки |
| contact | [Contact](../../com.aspose.email/contact) | Элемент контакта |

**Returns:**
java.lang.String - Uri контакта
### createDistributionList(ExchangeDistributionList distributionList, MailAddressCollection members) {#createDistributionList-com.aspose.email.ExchangeDistributionList-com.aspose.email.MailAddressCollection-}
```
public abstract String createDistributionList(ExchangeDistributionList distributionList, MailAddressCollection members)
```


Создаёт приватный список рассылки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| distributionList | [ExchangeDistributionList](../../com.aspose.email/exchangedistributionlist) | Объект [ExchangeDistributionList](../../com.aspose.email/exchangedistributionlist), содержащий информацию о списке рассылки для создания. |
| members | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | Объект [MailAddressCollection](../../com.aspose.email/mailaddresscollection), содержащий почтовые адреса списка рассылки для создания. |

**Returns:**
java.lang.String - Строка, содержащая Distribution List Id.
### createFolder(String name) {#createFolder-java.lang.String-}
```
public abstract ExchangeFolderInfo createFolder(String name)
```


Создаёт новую папку в корневой папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя новой папки |

**Returns:**
[ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) - Returns folder information
### createFolder(String name, int folderType) {#createFolder-java.lang.String-int-}
```
public abstract ExchangeFolderInfo createFolder(String name, int folderType)
```


Создаёт новую папку в корневой папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя новой папки |
| folderType | int | Тип папки |

**Returns:**
[ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) - Returns folder information
### createFolder(String parentFolderUri, String name) {#createFolder-java.lang.String-java.lang.String-}
```
public abstract ExchangeFolderInfo createFolder(String parentFolderUri, String name)
```


Создаёт новую папку с указанным именем в указанной родительской папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderUri | java.lang.String | Uri родительской папки. |
| имя | java.lang.String | Имя папки, которую нужно создать. |

**Returns:**
[ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo)
### createFolder(String parentFolderUri, String name, ExchangeFolderPermissionCollection permissions) {#createFolder-java.lang.String-java.lang.String-com.aspose.email.ExchangeFolderPermissionCollection-}
```
public abstract ExchangeFolderInfo createFolder(String parentFolderUri, String name, ExchangeFolderPermissionCollection permissions)
```


Создаёт новую папку

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderUri | java.lang.String | URI родительской папки |
| имя | java.lang.String | Имя новой папки |
| permissions | [ExchangeFolderPermissionCollection](../../com.aspose.email/exchangefolderpermissioncollection) | Разрешение на новую папку |

**Returns:**
[ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) - Returns folder information
### createFolder(String parentFolderUri, String name, ExchangeFolderPermissionCollection permissions, String folderClass) {#createFolder-java.lang.String-java.lang.String-com.aspose.email.ExchangeFolderPermissionCollection-java.lang.String-}
```
public abstract ExchangeFolderInfo createFolder(String parentFolderUri, String name, ExchangeFolderPermissionCollection permissions, String folderClass)
```


Создаёт новую папку

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderUri | java.lang.String | URI родительской папки |
| имя | java.lang.String | Имя новой папки |
| permissions | [ExchangeFolderPermissionCollection](../../com.aspose.email/exchangefolderpermissioncollection) | Разрешение на новую папку |
| folderClass | java.lang.String | Класс новой папки |

**Returns:**
[ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) - Returns folder information
### createFolder(String parentFolderUri, String name, int folderType) {#createFolder-java.lang.String-java.lang.String-int-}
```
public abstract ExchangeFolderInfo createFolder(String parentFolderUri, String name, int folderType)
```


Создаёт новую папку

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderUri | java.lang.String | URI родительской папки |
| имя | java.lang.String | Имя новой папки |
| folderType | int | Тип папки |

**Returns:**
[ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) - Returns folder information
### createInboxRule(InboxRule rule) {#createInboxRule-com.aspose.email.InboxRule-}
```
public abstract void createInboxRule(InboxRule rule)
```


Создает указанное правило входящих

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| rule | [InboxRule](../../com.aspose.email/inboxrule) | Правило входящей почты для создания |

### createInboxRule(InboxRule rule, String mailbox) {#createInboxRule-com.aspose.email.InboxRule-java.lang.String-}
```
public abstract void createInboxRule(InboxRule rule, String mailbox)
```


Создает указанное правило входящих

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| rule | [InboxRule](../../com.aspose.email/inboxrule) | Правило входящей почты для создания |
| почтовый ящик | java.lang.String | Почтовый ящик, для которого создаётся правило. Примечание: если он установлен в  null  или  empty , правило будет создано в почтовом ящике по умолчанию |

### createItem(MapiMessageItemBase item) {#createItem-com.aspose.email.MapiMessageItemBase-}
```
public abstract String createItem(MapiMessageItemBase item)
```


Создает указанный элемент в папке элементов по умолчанию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | Элемент для создания. |

**Returns:**
java.lang.String - Uri элемента
### createItem(String folderUri, MapiMessageItemBase item) {#createItem-java.lang.String-com.aspose.email.MapiMessageItemBase-}
```
public abstract String createItem(String folderUri, MapiMessageItemBase item)
```


Создает указанный элемент в указанной папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | URI папки, где должен быть создан элемент. |
| item | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | Элемент для создания. |

**Returns:**
java.lang.String - Uri элемента
### createItems(ExchangeStreamedItem[] items, String parentFolderUri) {#createItems-com.aspose.email.ExchangeStreamedItem---java.lang.String-}
```
public abstract ExchangeUploadItemResult[] createItems(ExchangeStreamedItem[] items, String parentFolderUri)
```


Создает указанные элементы в указанной папке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| items | [ExchangeStreamedItem\[\]](../../com.aspose.email/exchangestreameditem) | Элементы для загрузки. |
| parentFolderUri | java.lang.String | Указывает папку, в которой следует разместить элементы. |

**Returns:**
com.aspose.email.ExchangeUploadItemResult[] - Массив [ExchangeUploadItemResult](../../com.aspose.email/exchangeuploaditemresult).
### createPublicFolder(String name, ExchangeFolderPermissionCollection permissions) {#createPublicFolder-java.lang.String-com.aspose.email.ExchangeFolderPermissionCollection-}
```
public abstract ExchangeFolderInfo createPublicFolder(String name, ExchangeFolderPermissionCollection permissions)
```


Создает указанную общедоступную папку в корневой общедоступной папке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя новой папки. |
| permissions | [ExchangeFolderPermissionCollection](../../com.aspose.email/exchangefolderpermissioncollection) | Разрешение на новую папку |

**Returns:**
[ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) - Returns folder information
### createPublicFolder(String name, ExchangeFolderPermissionCollection permissions, int folderType) {#createPublicFolder-java.lang.String-com.aspose.email.ExchangeFolderPermissionCollection-int-}
```
public abstract ExchangeFolderInfo createPublicFolder(String name, ExchangeFolderPermissionCollection permissions, int folderType)
```


Создает указанную общедоступную папку в корневой общедоступной папке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя новой папки. |
| permissions | [ExchangeFolderPermissionCollection](../../com.aspose.email/exchangefolderpermissioncollection) | Разрешение на новую папку |
| folderType | int | Тип папки |

**Returns:**
[ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) - Returns folder information
### createPublicFolder(String parentFolderUri, String name, ExchangeFolderPermissionCollection permissions) {#createPublicFolder-java.lang.String-java.lang.String-com.aspose.email.ExchangeFolderPermissionCollection-}
```
public abstract ExchangeFolderInfo createPublicFolder(String parentFolderUri, String name, ExchangeFolderPermissionCollection permissions)
```


Создает указанную общедоступную папку в корневой общедоступной папке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderUri | java.lang.String | URI родительской папки |
| имя | java.lang.String | Имя новой папки. |
| permissions | [ExchangeFolderPermissionCollection](../../com.aspose.email/exchangefolderpermissioncollection) | Разрешение на новую папку |

**Returns:**
[ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) - Returns folder information
### createTask(ExchangeTask task) {#createTask-com.aspose.email.ExchangeTask-}
```
public abstract String createTask(ExchangeTask task)
```


Создает указанную задачу в папке задач по умолчанию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| task | [ExchangeTask](../../com.aspose.email/exchangetask) | Задача для создания. |

**Returns:**
java.lang.String - URI задачи.
### createTask(String folder, ExchangeTask task) {#createTask-java.lang.String-com.aspose.email.ExchangeTask-}
```
public abstract String createTask(String folder, ExchangeTask task)
```


Создает указанную задачу в указанной папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка, где должна быть создана задача. |
| task | [ExchangeTask](../../com.aspose.email/exchangetask) | Задача для создания. |

**Returns:**
java.lang.String - URI задачи.
### createUserConfiguration(UserConfiguration userConfiguration) {#createUserConfiguration-com.aspose.email.UserConfiguration-}
```
public abstract void createUserConfiguration(UserConfiguration userConfiguration)
```


Создает указанную пользовательскую конфигурацию

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| userConfiguration | [UserConfiguration](../../com.aspose.email/userconfiguration) | [UserConfiguration](../../com.aspose.email/userconfiguration) для создания. |

### delegateAccess(ExchangeDelegateUser delegateUser, String mailbox) {#delegateAccess-com.aspose.email.ExchangeDelegateUser-java.lang.String-}
```
public abstract void delegateAccess(ExchangeDelegateUser delegateUser, String mailbox)
```


Предоставляет доступ к указанному почтовому ящику указанному пользователю.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| delegateUser | [ExchangeDelegateUser](../../com.aspose.email/exchangedelegateuser) | [ExchangeDelegateUser](../../com.aspose.email/exchangedelegateuser) содержащий информацию о пользователе и настройки делегирования. |
| почтовый ящик | java.lang.String | Почтовый ящик, к которому предоставляется доступ. |

### delegateAccess(ExchangeDelegateUserCollection delegateUsers, String mailbox) {#delegateAccess-com.aspose.email.ExchangeDelegateUserCollection-java.lang.String-}
```
public abstract void delegateAccess(ExchangeDelegateUserCollection delegateUsers, String mailbox)
```


Предоставляет доступ к почтовому ящику указанным пользователям.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| delegateUsers | [ExchangeDelegateUserCollection](../../com.aspose.email/exchangedelegateusercollection) | [ExchangeDelegateUserCollection](../../com.aspose.email/exchangedelegateusercollection) содержащий информацию о пользователях и настройки делегирования. |
| почтовый ящик | java.lang.String | Почтовый ящик, к которому предоставляется доступ. |

### delegateAccess(String delegateSmtpAddress, int permissionLevel, String mailbox) {#delegateAccess-java.lang.String-int-java.lang.String-}
```
public abstract void delegateAccess(String delegateSmtpAddress, int permissionLevel, String mailbox)
```


Предоставляет доступ к основному почтовому ящику указанному пользователю.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| delegateSmtpAddress | java.lang.String | Основной SMTP-адрес пользователя. |
| permissionLevel | int | Уровень разрешения, предоставляемый пользователю на всех папках. |
| почтовый ящик | java.lang.String | Почтовый ящик, к которому предоставляется доступ. |

### deleteConversationItems(String conversationId) {#deleteConversationItems-java.lang.String-}
```
public abstract void deleteConversationItems(String conversationId)
```


Удаляет все элементы указанного разговора

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| conversationId | java.lang.String | Идентификатор беседы для удаления |

### deleteConversationItems(String conversationId, String contextFolderId) {#deleteConversationItems-java.lang.String-java.lang.String-}
```
public abstract void deleteConversationItems(String conversationId, String contextFolderId)
```


Удаляет элементы разговора, находящиеся в указанной папке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| conversationId | java.lang.String | Идентификатор беседы для удаления |
| contextFolderId | java.lang.String | Идентификатор папки, в которой удаляются элементы беседы. Примечание: если он установлен в null (или пустой), будут удалены все элементы беседы. |

### deleteDistributionList(ExchangeDistributionList distributionList, boolean deletePermanently) {#deleteDistributionList-com.aspose.email.ExchangeDistributionList-boolean-}
```
public abstract void deleteDistributionList(ExchangeDistributionList distributionList, boolean deletePermanently)
```


Удаляет список рассылки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| distributionList | [ExchangeDistributionList](../../com.aspose.email/exchangedistributionlist) | [ExchangeDistributionList](../../com.aspose.email/exchangedistributionlist) содержащий информацию о списке рассылки для удаления. |
| deletePermanently | boolean | Указывает, следует ли указанный список удалить навсегда или переместить в папку DeletedItems. |

### deleteFolder(String folderUri) {#deleteFolder-java.lang.String-}
```
public abstract void deleteFolder(String folderUri)
```


Удаляет папку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | URI папки |

### deleteFolder(String folderUri, boolean deletePermanently) {#deleteFolder-java.lang.String-boolean-}
```
public abstract void deleteFolder(String folderUri, boolean deletePermanently)
```


Удаляет папку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | URI папки |
| deletePermanently | boolean | Указывает, следует ли папку удалить навсегда или переместить в папку DeletedItems |

### deleteFolders(ExchangeFolderInfoCollection folders) {#deleteFolders-com.aspose.email.ExchangeFolderInfoCollection-}
```
public abstract void deleteFolders(ExchangeFolderInfoCollection folders)
```


Удаляет указанные папки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folders | [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) | [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) содержащий информацию о папках для удаления |

### deleteFolders(ExchangeFolderInfoCollection folders, boolean deletePermanently) {#deleteFolders-com.aspose.email.ExchangeFolderInfoCollection-boolean-}
```
public abstract void deleteFolders(ExchangeFolderInfoCollection folders, boolean deletePermanently)
```


Удаляет указанные папки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folders | [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) | [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) содержащий информацию о папках для удаления |
| deletePermanently | boolean | Указывает, следует ли папку удалить навсегда или переместить в папку DeletedItems |

### deleteFolders(System.Collections.Specialized.StringCollection folderUris) {#deleteFolders-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public abstract void deleteFolders(System.Collections.Specialized.StringCollection folderUris)
```


Удаляет указанные папки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUris | com.aspose.ms.System.Collections.Specialized.StringCollection | URI папок |

### deleteFolders(System.Collections.Specialized.StringCollection folderUris, boolean deletePermanently) {#deleteFolders-com.aspose.ms.System.Collections.Specialized.StringCollection-boolean-}
```
public abstract void deleteFolders(System.Collections.Specialized.StringCollection folderUris, boolean deletePermanently)
```


Удаляет папку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUris | com.aspose.ms.System.Collections.Specialized.StringCollection | URI папки |
| deletePermanently | boolean | Указывает, следует ли папку удалить навсегда или переместить в папку DeletedItems |

### deleteFromDistributionList(ExchangeDistributionList distributionList, MailAddressCollection members) {#deleteFromDistributionList-com.aspose.email.ExchangeDistributionList-com.aspose.email.MailAddressCollection-}
```
public abstract void deleteFromDistributionList(ExchangeDistributionList distributionList, MailAddressCollection members)
```


Удаляет участников из списка рассылки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| distributionList | [ExchangeDistributionList](../../com.aspose.email/exchangedistributionlist) | Список [ExchangeDistributionList](../../com.aspose.email/exchangedistributionlist), содержащий информацию о списке рассылки для обновления. |
| members | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) содержащий почтовые адреса для удаления. MailAddress должен содержать идентификатор. |

### deleteInboxRule(String ruleId) {#deleteInboxRule-java.lang.String-}
```
public abstract void deleteInboxRule(String ruleId)
```


Удаляет указанное правило входящих.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| ruleId | java.lang.String | Идентификатор правила входящих для удаления |

### deleteInboxRule(String ruleId, String mailbox) {#deleteInboxRule-java.lang.String-java.lang.String-}
```
public abstract void deleteInboxRule(String ruleId, String mailbox)
```


Удаляет указанное правило входящих.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| ruleId | java.lang.String | Идентификатор правила входящих для удаления |
| почтовый ящик | java.lang.String | Почтовый ящик, в котором находится правило. Примечание: если он установлен в  null  или  empty , правило будет искаться в почтовом ящике по умолчанию |

### deleteItem(String itemUri, DeletionOptions options) {#deleteItem-java.lang.String-com.aspose.email.DeletionOptions-}
```
public abstract void deleteItem(String itemUri, DeletionOptions options)
```


Удаляет указанный элемент.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| itemUri | java.lang.String | URI элемента |
| options | [DeletionOptions](../../com.aspose.email/deletionoptions) | Определяет параметры для удаления элемента |

### deleteItems(Iterable<String> itemUris, DeletionOptions options) {#deleteItems-java.lang.Iterable-java.lang.String--com.aspose.email.DeletionOptions-}
```
public abstract void deleteItems(Iterable<String> itemUris, DeletionOptions options)
```


Удаляет указанные элементы.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| itemUris | java.lang.Iterable<java.lang.String> | URI элементов |
| options | [DeletionOptions](../../com.aspose.email/deletionoptions) | Определяет параметры удаления элементов |

### deleteUserConfiguration(UserConfigurationName userConfigurationName) {#deleteUserConfiguration-com.aspose.email.UserConfigurationName-}
```
public abstract void deleteUserConfiguration(UserConfigurationName userConfigurationName)
```


Удаляет указанную пользовательскую конфигурацию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| userConfigurationName | [UserConfigurationName](../../com.aspose.email/userconfigurationname) | Указывает конфигурацию пользователя для удаления |

### disconnectPhoneCall(String callId) {#disconnectPhoneCall-java.lang.String-}
```
public abstract void disconnectPhoneCall(String callId)
```


Отключает телефонный звонок, указанный по идентификатору.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callId | java.lang.String | Идентификатор телефонного звонка. |

### emptyFolder(String folderUri) {#emptyFolder-java.lang.String-}
```
public abstract void emptyFolder(String folderUri)
```


Очищает указанный каталог. Подкаталоги не будут удалены; удалённые элементы будут перемещены в папку DeletedItems

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | Указывает каталог, который должен быть пустым |

### emptyFolder(String folderUri, int options) {#emptyFolder-java.lang.String-int-}
```
public abstract void emptyFolder(String folderUri, int options)
```


Очищает указанную папку

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | Указывает каталог, который должен быть пустым |
| options | int | Указывает параметры очистки каталога |

### expandDistributionList(MailAddress mailAddress) {#expandDistributionList-com.aspose.email.MailAddress-}
```
public abstract MailAddressCollection expandDistributionList(MailAddress mailAddress)
```


Разворачивает участников публичного списка рассылки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| mailAddress | [MailAddress](../../com.aspose.email/mailaddress) | Общедоступный [MailAddress](../../com.aspose.email/mailaddress) для расширения. |

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection) - A [MailAddressCollection](../../com.aspose.email/mailaddresscollection) that contains members from the specified public Distribution List.
### exportItems(String[] itemIds) {#exportItems-java.lang.String...-}
```
public abstract ExchangeStreamedItem[] exportItems(String[] itemIds)
```


Экспортирует указанные элементы из почтового ящика

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| itemIds | java.lang.String[] | Идентификаторы элементов для экспорта |

**Returns:**
com.aspose.email.ExchangeStreamedItem[] - Массив [ExchangeStreamedItem](../../com.aspose.email/exchangestreameditem)
### fetchAppointment(String appointmentUri) {#fetchAppointment-java.lang.String-}
```
public abstract Appointment fetchAppointment(String appointmentUri)
```


Получить указанную встречу с сервера.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| appointmentUri | java.lang.String | URI встречи для получения. |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - A fetched [Appointment](../../com.aspose.email/appointment).
### fetchAppointment(String appointmentUri, String folderUri) {#fetchAppointment-java.lang.String-java.lang.String-}
```
public abstract Appointment fetchAppointment(String appointmentUri, String folderUri)
```


Получить указанную встречу с сервера.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| appointmentUri | java.lang.String | URI встречи для получения. |
| folderUri | java.lang.String | URI родительской папки встреч. |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - A fetched [Appointment](../../com.aspose.email/appointment).
### fetchAttachment(String attachmentUri) {#fetchAttachment-java.lang.String-}
```
public abstract Attachment fetchAttachment(String attachmentUri)
```


Получает вложение

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| attachmentUri | java.lang.String | URI вложения |

**Returns:**
[Attachment](../../com.aspose.email/attachment) - [Attachment](../../com.aspose.email/attachment) that represents fetched attachment
### fetchContact(String contactUri) {#fetchContact-java.lang.String-}
```
public abstract MapiContact fetchContact(String contactUri)
```


Получает объект [MapiContact](../../com.aspose.email/mapicontact)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contactUri | java.lang.String | URI объекта контакта |

**Returns:**
[MapiContact](../../com.aspose.email/mapicontact) - [MapiContact](../../com.aspose.email/mapicontact) object
### fetchContact(String contactUri, Iterable<PropertyDescriptor> customProperties) {#fetchContact-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract MapiContact fetchContact(String contactUri, Iterable<PropertyDescriptor> customProperties)
```


Получает объект [MapiContact](../../com.aspose.email/mapicontact)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contactUri | java.lang.String | URI объекта контакта |
| customProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | Пользовательские свойства mapi для получения. |

**Returns:**
[MapiContact](../../com.aspose.email/mapicontact) - [MapiContact](../../com.aspose.email/mapicontact) object
### fetchConversationMessages(String conversationId) {#fetchConversationMessages-java.lang.String-}
```
public abstract MailMessageCollection fetchConversationMessages(String conversationId)
```


Получает указанные сообщения беседы

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| conversationId | java.lang.String | Id беседы |

**Returns:**
[MailMessageCollection](../../com.aspose.email/mailmessagecollection)
### fetchDistributionList(ExchangeDistributionList distributionList) {#fetchDistributionList-com.aspose.email.ExchangeDistributionList-}
```
public abstract MailAddressCollection fetchDistributionList(ExchangeDistributionList distributionList)
```


Получает участников приватного списка рассылки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| distributionList | [ExchangeDistributionList](../../com.aspose.email/exchangedistributionlist) | Список [ExchangeDistributionList](../../com.aspose.email/exchangedistributionlist), содержащий информацию о списке рассылки для получения. |

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection) - A [MailAddressCollection](../../com.aspose.email/mailaddresscollection) that contains members from the specified private Distribution List.
### fetchItem(String uri) {#fetchItem-java.lang.String-}
```
public abstract MapiMessage fetchItem(String uri)
```


Извлекает полный элемент с вложениями.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uri | java.lang.String | URI элемента. |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - [MapiMessage](../../com.aspose.email/mapimessage) object.
### fetchItem(String uri, Iterable<PropertyDescriptor> extendedProperties) {#fetchItem-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract MapiMessage fetchItem(String uri, Iterable<PropertyDescriptor> extendedProperties)
```


Извлекает полный элемент с вложениями.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uri | java.lang.String | URI элемента. |
| extendedProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | Указанные свойства для получения. |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - [MapiMessage](../../com.aspose.email/mapimessage) object.
### fetchMapiCalendar(Iterable<String> calendarUris) {#fetchMapiCalendar-java.lang.Iterable-java.lang.String--}
```
public abstract System.Collections.Generic.IGenericList<MapiCalendar> fetchMapiCalendar(Iterable<String> calendarUris)
```


Получает массив объектов [MapiCalendar](../../com.aspose.email/mapicalendar).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarUris | java.lang.Iterable<java.lang.String> | Список URI календарей для получения. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericList<com.aspose.email.MapiCalendar> - Получить массив объектов [MapiCalendar](../../com.aspose.email/mapicalendar).
### fetchMapiCalendar(Iterable<String> calendarUris, Iterable<PropertyDescriptor> customProperties) {#fetchMapiCalendar-java.lang.Iterable-java.lang.String--java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract System.Collections.Generic.IGenericList<MapiCalendar> fetchMapiCalendar(Iterable<String> calendarUris, Iterable<PropertyDescriptor> customProperties)
```


Получает массив объектов [MapiCalendar](../../com.aspose.email/mapicalendar).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarUris | java.lang.Iterable<java.lang.String> | Список URI календарей для получения. |
| customProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | Пользовательские свойства mapi для получения. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericList<com.aspose.email.MapiCalendar> - Получить массив объектов [MapiCalendar](../../com.aspose.email/mapicalendar).
### fetchMapiCalendar(String calendarUri) {#fetchMapiCalendar-java.lang.String-}
```
public abstract MapiCalendar fetchMapiCalendar(String calendarUri)
```


Получает объект [MapiCalendar](../../com.aspose.email/mapicalendar).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarUri | java.lang.String | URI календаря для получения. |

**Returns:**
[MapiCalendar](../../com.aspose.email/mapicalendar) - Fetch [MapiCalendar](../../com.aspose.email/mapicalendar) object.
### fetchMapiCalendar(String calendarUri, Iterable<PropertyDescriptor> customProperties) {#fetchMapiCalendar-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract MapiCalendar fetchMapiCalendar(String calendarUri, Iterable<PropertyDescriptor> customProperties)
```


Получает объект [MapiCalendar](../../com.aspose.email/mapicalendar).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarUri | java.lang.String | URI календаря для получения. |
| customProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | Пользовательские свойства mapi для получения. |

**Returns:**
[MapiCalendar](../../com.aspose.email/mapicalendar) - Fetch [MapiCalendar](../../com.aspose.email/mapicalendar) object.
### fetchMapiMessage(String uri) {#fetchMapiMessage-java.lang.String-}
```
public abstract MapiMessage fetchMapiMessage(String uri)
```


Получает указанное сообщение

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uri | java.lang.String | Строка, содержащая URI сообщения для получения |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - Fetched [MapiMessage](../../com.aspose.email/mapimessage).
### fetchMapiMessage(String uri, Iterable<PropertyDescriptor> extendedProperties) {#fetchMapiMessage-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract MapiMessage fetchMapiMessage(String uri, Iterable<PropertyDescriptor> extendedProperties)
```


Получает указанное сообщение

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uri | java.lang.String | Строка, содержащая URI сообщения для получения |
| extendedProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | Перечисление расширенных свойств |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - Fetched [MapiMessage](../../com.aspose.email/mapimessage).
### fetchMapiMessages(Iterable<String> uris) {#fetchMapiMessages-java.lang.Iterable-java.lang.String--}
```
public abstract MapiMessage[] fetchMapiMessages(Iterable<String> uris)
```


Получает указанные сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uris | java.lang.Iterable<java.lang.String> | A  IEnumerable\{String\}IEnumerable<string>  "/> содержащий URI сообщений для получения |

**Returns:**
com.aspose.email.MapiMessage[] - Массив объектов [MapiMessage](../../com.aspose.email/mapimessage), содержащих полученные сообщения
### fetchMapiMessages(Iterable<String> uris, Iterable<PropertyDescriptor> extendedProperties) {#fetchMapiMessages-java.lang.Iterable-java.lang.String--java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract MapiMessage[] fetchMapiMessages(Iterable<String> uris, Iterable<PropertyDescriptor> extendedProperties)
```


Получает указанные сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uris | java.lang.Iterable<java.lang.String> | StringCollection, содержащий URI сообщений для получения |
| extendedProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | Перечисление расширенных свойств |

**Returns:**
com.aspose.email.MapiMessage[] - Массив объектов [MapiMessage](../../com.aspose.email/mapimessage), содержащих полученные сообщения
### fetchMapiNote(String noteUri) {#fetchMapiNote-java.lang.String-}
```
public abstract MapiNote fetchMapiNote(String noteUri)
```


Получает объект [MapiNote](../../com.aspose.email/mapinote).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| noteUri | java.lang.String | URI заметки для получения. |

**Returns:**
[MapiNote](../../com.aspose.email/mapinote) - [MapiNote](../../com.aspose.email/mapinote) object.
### fetchMapiNote(String noteUri, Iterable<PropertyDescriptor> customProperties) {#fetchMapiNote-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract MapiNote fetchMapiNote(String noteUri, Iterable<PropertyDescriptor> customProperties)
```


Получает объект [MapiNote](../../com.aspose.email/mapinote).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| noteUri | java.lang.String | URI заметки для получения. |
| customProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | Пользовательские свойства mapi для получения. |

**Returns:**
[MapiNote](../../com.aspose.email/mapinote) - [MapiNote](../../com.aspose.email/mapinote) object.
### fetchMapiNotes(Iterable<String> noteUris) {#fetchMapiNotes-java.lang.Iterable-java.lang.String--}
```
public abstract System.Collections.Generic.IGenericList<MapiNote> fetchMapiNotes(Iterable<String> noteUris)
```


Получает массив объектов [MapiNote](../../com.aspose.email/mapinote).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| noteUris | java.lang.Iterable<java.lang.String> | Список URI заметок для получения. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericList<com.aspose.email.MapiNote> - Получить массив объектов [MapiNote](../../com.aspose.email/mapinote).
### fetchMapiNotes(Iterable<String> noteUris, Iterable<PropertyDescriptor> customProperties) {#fetchMapiNotes-java.lang.Iterable-java.lang.String--java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract System.Collections.Generic.IGenericList<MapiNote> fetchMapiNotes(Iterable<String> noteUris, Iterable<PropertyDescriptor> customProperties)
```


Получает массив объектов [MapiNote](../../com.aspose.email/mapinote).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| noteUris | java.lang.Iterable<java.lang.String> | Список URI заметок для получения. |
| customProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | Пользовательские свойства mapi для получения. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericList<com.aspose.email.MapiNote> - Получить массив объектов [MapiNote](../../com.aspose.email/mapinote).
### fetchMapiTask(String taskUri) {#fetchMapiTask-java.lang.String-}
```
public abstract MapiTask fetchMapiTask(String taskUri)
```


Получает объект [MapiTask](../../com.aspose.email/mapitask).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| taskUri | java.lang.String | URI задачи для получения. |

**Returns:**
[MapiTask](../../com.aspose.email/mapitask) - [MapiTask](../../com.aspose.email/mapitask) object.
### fetchMapiTask(String taskUri, Iterable<PropertyDescriptor> customProperties) {#fetchMapiTask-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract MapiTask fetchMapiTask(String taskUri, Iterable<PropertyDescriptor> customProperties)
```


Получает объект [MapiTask](../../com.aspose.email/mapitask).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| taskUri | java.lang.String | URI задачи для получения. |
| customProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | Пользовательские свойства mapi для получения. |

**Returns:**
[MapiTask](../../com.aspose.email/mapitask) - [MapiTask](../../com.aspose.email/mapitask) object.
### fetchMapiTasks(Iterable<String> taskUris) {#fetchMapiTasks-java.lang.Iterable-java.lang.String--}
```
public abstract System.Collections.Generic.IGenericList<MapiTask> fetchMapiTasks(Iterable<String> taskUris)
```


Получает массив объектов [MapiTask](../../com.aspose.email/mapitask).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| taskUris | java.lang.Iterable<java.lang.String> | Список URI задач, которые необходимо получить. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericList<com.aspose.email.MapiTask> - Получить массив объектов [MapiTask](../../com.aspose.email/mapitask).
### fetchMapiTasks(Iterable<String> taskUris, Iterable<PropertyDescriptor> customProperties) {#fetchMapiTasks-java.lang.Iterable-java.lang.String--java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract System.Collections.Generic.IGenericList<MapiTask> fetchMapiTasks(Iterable<String> taskUris, Iterable<PropertyDescriptor> customProperties)
```


Получает массив объектов [MapiTask](../../com.aspose.email/mapitask).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| taskUris | java.lang.Iterable<java.lang.String> | Список URI задач, которые необходимо получить. |
| customProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | Пользовательские свойства mapi для получения. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericList<com.aspose.email.MapiTask> - Получить массив объектов [MapiTask](../../com.aspose.email/mapitask).
### fetchMessage(String messageUri) {#fetchMessage-java.lang.String-}
```
public abstract MailMessage fetchMessage(String messageUri)
```


Получает сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | java.lang.String | URI сообщения. |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - Returns a message
### fetchMessage(String messageUri, Iterable<PropertyDescriptor> extendedProperties) {#fetchMessage-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract MailMessage fetchMessage(String messageUri, Iterable<PropertyDescriptor> extendedProperties)
```


Получает сообщение с сервера

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | java.lang.String | URI сообщения |
| extendedProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | Перечисление расширенных свойств |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - [MailMessage](../../com.aspose.email/mailmessage) that represents e-mail message, if custom properties have been found and set you can access them using  MailMessage.Headers ([MailMessage.getHeaders](../../com.aspose.email/mailmessage\#getHeaders)) collection.
### fetchMessages(ExchangeMessageInfoCollection messageInfos) {#fetchMessages-com.aspose.email.ExchangeMessageInfoCollection-}
```
public abstract MailMessageCollection fetchMessages(ExchangeMessageInfoCollection messageInfos)
```


Получает указанные сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageInfos | [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) | A  IEnumerable\{ExchangeMessageInfo\}IEnumerable<ExchangeMessageInfo>  "/> сообщений, которые необходимо получить |

**Returns:**
[MailMessageCollection](../../com.aspose.email/mailmessagecollection) - A [MailMessageCollection](../../com.aspose.email/mailmessagecollection) containing fetched messages
### fetchMessages(System.Collections.Specialized.StringCollection messageUris) {#fetchMessages-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public abstract MailMessageCollection fetchMessages(System.Collections.Specialized.StringCollection messageUris)
```


Получает указанные сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUris | com.aspose.ms.System.Collections.Specialized.StringCollection | StringCollection, содержащий URI сообщений для получения |

**Returns:**
[MailMessageCollection](../../com.aspose.email/mailmessagecollection) - A [MailMessageCollection](../../com.aspose.email/mailmessagecollection) containing fetched messages
### fetchMessages(Iterable<String> uris) {#fetchMessages-java.lang.Iterable-java.lang.String--}
```
public abstract MailMessageCollection fetchMessages(Iterable<String> uris)
```


Получает указанные сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uris | java.lang.Iterable<java.lang.String> | StringCollection, содержащий URI сообщений для получения |

**Returns:**
[MailMessageCollection](../../com.aspose.email/mailmessagecollection) - A [MailMessageCollection](../../com.aspose.email/mailmessagecollection) containing fetched messages
### fetchMessages(Iterable<String> uris, Iterable<PropertyDescriptor> extendedProperties) {#fetchMessages-java.lang.Iterable-java.lang.String--java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract MailMessageCollection fetchMessages(Iterable<String> uris, Iterable<PropertyDescriptor> extendedProperties)
```


Получает указанные сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uris | java.lang.Iterable<java.lang.String> | StringCollection, содержащий URI сообщений для получения |
| extendedProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | Перечисление расширенных свойств |

**Returns:**
[MailMessageCollection](../../com.aspose.email/mailmessagecollection) - A [MailMessageCollection](../../com.aspose.email/mailmessagecollection) containing fetched messages
### fetchTask(String taskUri) {#fetchTask-java.lang.String-}
```
public abstract ExchangeTask fetchTask(String taskUri)
```


Получает указанную задачу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| taskUri | java.lang.String | URI задачи. |

**Returns:**
[ExchangeTask](../../com.aspose.email/exchangetask) - A fetched [ExchangeTask](../../com.aspose.email/exchangetask)
### findConversations(String folderId) {#findConversations-java.lang.String-}
```
public abstract ExchangeConversation[] findConversations(String folderId)
```


Находит беседы в указанной папке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderId | java.lang.String | Идентификатор папки, в которой производится поиск |

**Returns:**
com.aspose.email.ExchangeConversation[] - Массив найденных [ExchangeConversation](../../com.aspose.email/exchangeconversation)
### findMessageTrackingReport(FindMessageTrackingReportOptions options) {#findMessageTrackingReport-com.aspose.email.FindMessageTrackingReportOptions-}
```
public abstract MessageTrackingReportInfo[] findMessageTrackingReport(FindMessageTrackingReportOptions options)
```


Находит сообщения, соответствующие указанным критериям.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| options | [FindMessageTrackingReportOptions](../../com.aspose.email/findmessagetrackingreportoptions) | Параметры, определяющие критерий поиска |

**Returns:**
com.aspose.email.MessageTrackingReportInfo[] - Массив [MessageTrackingReportInfo](../../com.aspose.email/messagetrackingreportinfo), представляющий информацию об отчёте отслеживания сообщения
### findPeople(String folderUri, MailQuery query, int maxNumberOfItems) {#findPeople-java.lang.String-com.aspose.email.MailQuery-int-}
```
public abstract Contact[] findPeople(String folderUri, MailQuery query, int maxNumberOfItems)
```


Находит контакты, находящиеся в личном почтовом ящике указанного пользователя на сервере.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | URI папки. |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) представляющий критерий поиска контактов. |
| maxNumberOfItems | int | Максимальное количество элементов. |

**Returns:**
com.aspose.email.Contact[] - Массив [Contact](../../com.aspose.email/contact), представляющий информацию о контакте.
### findPeople(String queryString, int maxNumberOfItems) {#findPeople-java.lang.String-int-}
```
public abstract Contact[] findPeople(String queryString, int maxNumberOfItems)
```


Находит контакты, находящиеся в глобальном списке адресов (GAL) на сервере.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| queryString | java.lang.String | Представляет критерий поиска контактов. |
| maxNumberOfItems | int | Максимальное количество элементов. |

**Returns:**
com.aspose.email.Contact[] - Массив [Contact](../../com.aspose.email/contact), представляющий информацию о контакте.
### folderExists(String parentFolderUri, String folderName) {#folderExists-java.lang.String-java.lang.String-}
```
public abstract boolean folderExists(String parentFolderUri, String folderName)
```


Проверяет, существует ли указанная папка.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderUri | java.lang.String | Uri родительской папки. |
| folderName | java.lang.String | Имя папки. |

**Returns:**
boolean -  true  если указанная папка существует в указанной родительской папке; иначе,  false .
### folderExists(String parentFolderUri, String folderName, ExchangeFolderInfo[] folder) {#folderExists-java.lang.String-java.lang.String-com.aspose.email.ExchangeFolderInfo---}
```
public abstract boolean folderExists(String parentFolderUri, String folderName, ExchangeFolderInfo[] folder)
```


Проверяет, существует ли указанная папка.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderUri | java.lang.String | Uri родительской папки. |
| folderName | java.lang.String | Имя папки. |
| folder | [ExchangeFolderInfo\[\]](../../com.aspose.email/exchangefolderinfo) | A [ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) представляющий найденную информацию о папке, если папка существует. |

**Returns:**
boolean -  true  если указанная папка существует в указанной родительской папке; иначе,  false .
### forward(MailMessage message, ExchangeMessageInfo referencedMessage) {#forward-com.aspose.email.MailMessage-com.aspose.email.ExchangeMessageInfo-}
```
public abstract void forward(MailMessage message, ExchangeMessageInfo referencedMessage)
```


Переслать сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | The [MailMessage](../../com.aspose.email/mailmessage) представляющий предварительно составленное сообщение для пересылки. |
| referencedMessage | [ExchangeMessageInfo](../../com.aspose.email/exchangemessageinfo) | The [ExchangeMessageInfo](../../com.aspose.email/exchangemessageinfo) представляющий оригинальное сообщение. |

### forward(MailMessage message, String referencedUri) {#forward-com.aspose.email.MailMessage-java.lang.String-}
```
public abstract void forward(MailMessage message, String referencedUri)
```


Переслать сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | The [MailMessage](../../com.aspose.email/mailmessage) представляющий предварительно составленное сообщение для пересылки. |
| referencedUri | java.lang.String | URI, представляющий оригинальное сообщение. |

### getCalendarFolderEventFilter() {#getCalendarFolderEventFilter--}
```
public abstract int getCalendarFolderEventFilter()
```


Указывает типы событий для папки календаря

**Returns:**
int
### getCallInfo(String callId) {#getCallInfo-java.lang.String-}
```
public abstract CallInformation getCallInfo(String callId)
```


Получает информацию о телефонном звонке по идентификатору вызова

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callId | java.lang.String | идентификатор вызова |

**Returns:**
[CallInformation](../../com.aspose.email/callinformation) - Returns phone call information object
### getContact(ObjectIdentifier contactId) {#getContact-com.aspose.email.ObjectIdentifier-}
```
public abstract Contact getContact(ObjectIdentifier contactId)
```


Получает информацию о контакте согласно указанному идентификатору.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contactId | [ObjectIdentifier](../../com.aspose.email/objectidentifier) | Идентификатор контакта |

**Returns:**
[Contact](../../com.aspose.email/contact) - Contact information
### getContact(ObjectIdentifier contactId, int options) {#getContact-com.aspose.email.ObjectIdentifier-int-}
```
public abstract Contact getContact(ObjectIdentifier contactId, int options)
```


Получает информацию о контакте согласно указанному идентификатору.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contactId | [ObjectIdentifier](../../com.aspose.email/objectidentifier) | Идентификатор контакта |
| options | int | Настройки для получения контакта. |

**Returns:**
[Contact](../../com.aspose.email/contact) - Contact information
### getContact(String contactId) {#getContact-java.lang.String-}
```
public abstract Contact getContact(String contactId)
```


Получает информацию о контакте согласно указанному идентификатору.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contactId | java.lang.String | Идентификатор контакта |

**Returns:**
[Contact](../../com.aspose.email/contact) - Contact information
### getContact(String contactId, int options) {#getContact-java.lang.String-int-}
```
public abstract Contact getContact(String contactId, int options)
```


Получает информацию о контакте согласно указанному идентификатору.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contactId | java.lang.String | Идентификатор контакта |
| options | int | Настройки для получения контакта. |

**Returns:**
[Contact](../../com.aspose.email/contact) - Contact information
### getContacts(String folder) {#getContacts-java.lang.String-}
```
public abstract Contact[] getContacts(String folder)
```


Выводит список контактов, находящихся в указанной папке на сервере

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка для поиска контактов |

**Returns:**
com.aspose.email.Contact[] - Массив прочитанных [Contact](../../com.aspose.email/contact), представляющих информацию о контакте
### getContacts(String folder, int options) {#getContacts-java.lang.String-int-}
```
public abstract Contact[] getContacts(String folder, int options)
```


Выводит список контактов, находящихся в указанной папке на сервере

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка для поиска контактов |
| options | int | Перечисляет параметры списка контактов |

**Returns:**
com.aspose.email.Contact[] - Массив прочитанных [Contact](../../com.aspose.email/contact), представляющих информацию о контакте
### getContactsFolderEventFilter() {#getContactsFolderEventFilter--}
```
public abstract int getContactsFolderEventFilter()
```


Указывает типы событий для папки Контакты

**Returns:**
int
### getCurrentCalendarFolderUri() {#getCurrentCalendarFolderUri--}
```
public abstract String getCurrentCalendarFolderUri()
```


Получает или задаёт URI текущей папки календаря

**Returns:**
java.lang.String
### getDeletedItemsFolderEventFilter() {#getDeletedItemsFolderEventFilter--}
```
public abstract int getDeletedItemsFolderEventFilter()
```


Указывает типы событий для папки Удалённые элементы

**Returns:**
int
### getDraftsFolderEventFilter() {#getDraftsFolderEventFilter--}
```
public abstract int getDraftsFolderEventFilter()
```


Указывает типы событий для папки Черновики

**Returns:**
int
### getEnableDecompression() {#getEnableDecompression--}
```
public abstract boolean getEnableDecompression()
```


Получает или задаёт значение, указывающее, включено ли распаковывание

**Returns:**
boolean
### getExchangeType() {#getExchangeType--}
```
public abstract int getExchangeType()
```


Получает информацию о текущей версии MS Exchange.

**Returns:**
int - Возвращает версию сервера Exchange
### getFolderInfo(String folder) {#getFolderInfo-java.lang.String-}
```
public abstract ExchangeFolderInfo getFolderInfo(String folder)
```


Получает информацию о папке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | URI папки или имя выделенной папки |

**Returns:**
[ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) - A [ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) that represents the folder information
### getFolderPermissions(String folderUrl) {#getFolderPermissions-java.lang.String-}
```
public abstract ExchangePermissionCollection getFolderPermissions(String folderUrl)
```


Получает разрешения папки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUrl | java.lang.String | URL папки. |

**Returns:**
[ExchangePermissionCollection](../../com.aspose.email/exchangepermissioncollection) - The [ExchangePermissionCollection](../../com.aspose.email/exchangepermissioncollection)
### getHeaders() {#getHeaders--}
```
public abstract System.Collections.Generic.List<System.Collections.Generic.KeyValuePair<String,String>> getHeaders()
```


Получает массив пар имя‑значение, которые добавляются в WebHeaderCollection в запросе EWS.

**Returns:**
com.aspose.ms.System.Collections.Generic.List<com.aspose.ms.System.Collections.Generic.KeyValuePair<java.lang.String,java.lang.String>>
### getInboxFolderEventFilter() {#getInboxFolderEventFilter--}
```
public abstract int getInboxFolderEventFilter()
```


Указывает типы событий для папки Входящие

**Returns:**
int
### getInboxRules() {#getInboxRules--}
```
public abstract InboxRule[] getInboxRules()
```


Получает правила входящих сообщений

**Returns:**
com.aspose.email.InboxRule[] - Массив [InboxRule](../../com.aspose.email/inboxrule)
### getInboxRules(String mailbox) {#getInboxRules-java.lang.String-}
```
public abstract InboxRule[] getInboxRules(String mailbox)
```


Получает правила входящих сообщений

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| почтовый ящик | java.lang.String | Почтовый ящик для чтения правил входящих. Примечание: если он установлен в  null  или  empty , правила будут прочитаны из почтового ящика по умолчанию |

**Returns:**
com.aspose.email.InboxRule[] - Массив [InboxRule](../../com.aspose.email/inboxrule)
### getJournalFolderEventFilter() {#getJournalFolderEventFilter--}
```
public abstract int getJournalFolderEventFilter()
```


Указывает типы событий для папки Журнал

**Returns:**
int
### getLogFileName() {#getLogFileName--}
```
public abstract String getLogFileName()
```


Получает или задает имя файла журнала.

**Returns:**
java.lang.String
### getMailTips(GetMailTipsOptions options) {#getMailTips-com.aspose.email.GetMailTipsOptions-}
```
public abstract MailTips[] getMailTips(GetMailTipsOptions options)
```


Получает подсказки по почте

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| options | [GetMailTipsOptions](../../com.aspose.email/getmailtipsoptions) | Параметры, определяющие критерий поиска |

**Returns:**
com.aspose.email.MailTips[] - Массив [MailTips](../../com.aspose.email/mailtips)
### getMailboxInfo() {#getMailboxInfo--}
```
public abstract ExchangeMailboxInfo getMailboxInfo()
```


Получает информацию о почтовом ящике.

**Returns:**
[ExchangeMailboxInfo](../../com.aspose.email/exchangemailboxinfo) - [ExchangeMailboxInfo](../../com.aspose.email/exchangemailboxinfo) that represents mailbox information
### getMailboxInfo(String mailbox) {#getMailboxInfo-java.lang.String-}
```
public abstract ExchangeMailboxInfo getMailboxInfo(String mailbox)
```


Получает информацию о почтовом ящике

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| почтовый ящик | java.lang.String | Почтовый ящик для чтения. |

**Returns:**
[ExchangeMailboxInfo](../../com.aspose.email/exchangemailboxinfo) - [ExchangeMailboxInfo](../../com.aspose.email/exchangemailboxinfo) that represents mailbox information
### getMailboxSize() {#getMailboxSize--}
```
public abstract long getMailboxSize()
```


Получает размер почтового ящика. Пожалуйста, обратите внимание, что эта операция выполняется рекурсивно для всех подпапок и может занять некоторое время

**Returns:**
long - размер почтового ящика в байтах
### getMailboxSize(String mailbox) {#getMailboxSize-java.lang.String-}
```
public abstract long getMailboxSize(String mailbox)
```


Получает размер почтового ящика

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| почтовый ящик | java.lang.String | Почтовый ящик. |

**Returns:**
long - размер почтового ящика в байтах
### getMailboxSizeEx(String folderUri) {#getMailboxSizeEx-java.lang.String-}
```
public abstract long getMailboxSizeEx(String folderUri)
```


Получает размер почтового ящика. Обратите внимание, что эта операция выполняется рекурсивно для всех подпапок и может занять некоторое время

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | Uri папки |

**Returns:**
long - размер почтового ящика в байтах
### getMailboxUri() {#getMailboxUri--}
```
public abstract String getMailboxUri()
```


Получает или задаёт URI почтового ящика.

**Returns:**
java.lang.String
### getMailboxes() {#getMailboxes--}
```
public abstract Contact[] getMailboxes()
```


Список почтовых ящиков с SMTP-адресами. Примечание: максимальное количество возвращаемых контактов — 100. Это ограничение используемой операции EWS.

**Returns:**
com.aspose.email.Contact[] - Контакты, представляющие информацию о контакте
### getMessageTrackingReport(GetMessageTrackingReportOptions options) {#getMessageTrackingReport-com.aspose.email.GetMessageTrackingReportOptions-}
```
public abstract MessageTrackingReport getMessageTrackingReport(GetMessageTrackingReportOptions options)
```


Получает отчёт отслеживания сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| options | [GetMessageTrackingReportOptions](../../com.aspose.email/getmessagetrackingreportoptions) | Параметры, определяющие критерий поиска |

**Returns:**
[MessageTrackingReport](../../com.aspose.email/messagetrackingreport) - A found [MessageTrackingReport](../../com.aspose.email/messagetrackingreport) or  null  if no message tracking report was found
### getNotesFolderEventFilter() {#getNotesFolderEventFilter--}
```
public abstract int getNotesFolderEventFilter()
```


Указывает типы событий для папки Заметки

**Returns:**
int
### getNotificationTimeout() {#getNotificationTimeout--}
```
public abstract int getNotificationTimeout()
```


Определяет тайм‑аут для уведомлений сервера

**Returns:**
int
### getNotificationsCheckInterval() {#getNotificationsCheckInterval--}
```
public abstract int getNotificationsCheckInterval()
```


Определяет интервал проверки уведомлений

**Returns:**
int
### getOutboxFolderEventFilter() {#getOutboxFolderEventFilter--}
```
public abstract int getOutboxFolderEventFilter()
```


Указывает типы событий для папки Исходящие

**Returns:**
int
### getReconnectCount() {#getReconnectCount--}
```
public abstract int getReconnectCount()
```


Получает или задает количество попыток повторного подключения при разрывах соединения.

**Returns:**
int
### getReturnClientRequestId() {#getReturnClientRequestId--}
```
public abstract boolean getReturnClientRequestId()
```


Получает или задает флаг, указывающий, требуется ли клиенту, чтобы сервер возвращал идентификатор запроса.

**Returns:**
boolean
### getRootFolderEventFilter() {#getRootFolderEventFilter--}
```
public abstract int getRootFolderEventFilter()
```


Указывает типы событий для корневой папки

**Returns:**
int
### getSentItemsFolderEventFilter() {#getSentItemsFolderEventFilter--}
```
public abstract int getSentItemsFolderEventFilter()
```


Указывает типы событий для папки Отправленные

**Returns:**
int
### getServerTimeZoneIds() {#getServerTimeZoneIds--}
```
public abstract String[] getServerTimeZoneIds()
```


Метод GetServerTimeZoneIds возвращает информацию о идентификаторах часовых поясов, доступных на сервере Exchange.

**Returns:**
java.lang.String[] - Возвращает массив идентификаторов часовых поясов, доступных на сервере Exchange.
### getServerTimeZoneIds(Iterable<String> timeZoneIds) {#getServerTimeZoneIds-java.lang.Iterable-java.lang.String--}
```
public abstract String[] getServerTimeZoneIds(Iterable<String> timeZoneIds)
```


Метод GetServerTimeZoneIds возвращает информацию о идентификаторах часовых поясов, доступных на сервере Exchange.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| timeZoneIds | java.lang.Iterable<java.lang.String> | Идентификаторы часовых поясов для проверки их наличия на сервере. |

**Returns:**
java.lang.String[] - Возвращает массив идентификаторов часовых поясов, доступных на сервере Exchange.
### getServerTimeZoneIds(String[] timeZoneIds) {#getServerTimeZoneIds-java.lang.String...-}
```
public abstract String[] getServerTimeZoneIds(String[] timeZoneIds)
```


Метод GetServerTimeZoneIds возвращает информацию о идентификаторах часовых поясов, доступных на сервере Exchange.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| timeZoneIds | java.lang.String[] | Идентификаторы часовых поясов для проверки их наличия на сервере. |

**Returns:**
java.lang.String[] - Возвращает массив идентификаторов часовых поясов, доступных на сервере Exchange.
### getServerVersion() {#getServerVersion--}
```
public abstract int getServerVersion()
```


Получает информацию о текущей версии MS Exchange.

**Returns:**
int
### getTasksFolderEventFilter() {#getTasksFolderEventFilter--}
```
public abstract int getTasksFolderEventFilter()
```


Указывает типы событий для папки Задачи

**Returns:**
int
### getTimezoneId() {#getTimezoneId--}
```
public abstract String getTimezoneId()
```


Получает или задает идентификатор часового пояса

**Returns:**
java.lang.String
### getUMConfiguration() {#getUMConfiguration--}
```
public abstract UnifiedMessagingConfiguration getUMConfiguration()
```


Получает конфигурацию унифицированных сообщений

**Returns:**
[UnifiedMessagingConfiguration](../../com.aspose.email/unifiedmessagingconfiguration) - Returns unified messaging configuration
### getUseDateInLogFileName() {#getUseDateInLogFileName--}
```
public abstract boolean getUseDateInLogFileName()
```


Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала.

**Returns:**
boolean
### getUseSlashAsFolderSeparator() {#getUseSlashAsFolderSeparator--}
```
public abstract boolean getUseSlashAsFolderSeparator()
```


Получает или задает значение, определяющее, используется ли символ '/' в качестве разделителя папок.

**Returns:**
boolean
### getUserConfiguration(UserConfigurationName userConfigurationName) {#getUserConfiguration-com.aspose.email.UserConfigurationName-}
```
public abstract UserConfiguration getUserConfiguration(UserConfigurationName userConfigurationName)
```


Получает указанную конфигурацию пользователя

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| userConfigurationName | [UserConfigurationName](../../com.aspose.email/userconfigurationname) | Указывает пользовательскую конфигурацию для поиска |

**Returns:**
[UserConfiguration](../../com.aspose.email/userconfiguration) - A received [UserConfiguration](../../com.aspose.email/userconfiguration)
### getVersionInfo() {#getVersionInfo--}
```
public abstract String getVersionInfo()
```


Возвращает информацию о версии сервера Exchange

**Returns:**
java.lang.String - Возвращает информацию о версии сервера Exchange
### impersonateUser(int valueType, String value) {#impersonateUser-int-java.lang.String-}
```
public abstract void impersonateUser(int valueType, String value)
```


Выполняет имитацию пользователя.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| valueType | int | Значение перечисления ItemChoiceType, используемое для имперсонации. |
| value | java.lang.String | Имя элемента. |

### listAppointments() {#listAppointments--}
```
public abstract Appointment[] listAppointments()
```


Получает список встреч для папки календаря по умолчанию

**Returns:**
com.aspose.email.Appointment[] - Возвращает массив встреч
### listAppointments(boolean recursive) {#listAppointments-boolean-}
```
public abstract Appointment[] listAppointments(boolean recursive)
```


Получает список встреч для папки календаря по умолчанию

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| рекурсивный | boolean | Указывает, является ли список рекурсивным или нет. |

**Returns:**
com.aspose.email.Appointment[] - Возвращает массив встреч
### listAppointments(MailQuery query) {#listAppointments-com.aspose.email.MailQuery-}
```
public abstract Appointment[] listAppointments(MailQuery query)
```


Получает список встреч для папки календаря по умолчанию

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) который представляет критерии поиска встреч. |

**Returns:**
com.aspose.email.Appointment[] - Возвращает массив встреч
### listAppointments(MailQuery query, boolean recursive) {#listAppointments-com.aspose.email.MailQuery-boolean-}
```
public abstract Appointment[] listAppointments(MailQuery query, boolean recursive)
```


Получает список встреч для папки календаря по умолчанию

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) который представляет критерии поиска встреч. |
| рекурсивный | boolean | Указывает, является ли список рекурсивным или нет. |

**Returns:**
com.aspose.email.Appointment[] - Возвращает массив встреч
### listAppointments(String folderUri) {#listAppointments-java.lang.String-}
```
public abstract Appointment[] listAppointments(String folderUri)
```


Получает список встреч для указанной папки календаря

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | Папка для поиска встреч. |

**Returns:**
com.aspose.email.Appointment[] - Возвращает массив встреч
### listAppointments(String folderUri, boolean recursive) {#listAppointments-java.lang.String-boolean-}
```
public abstract Appointment[] listAppointments(String folderUri, boolean recursive)
```


Получает список встреч для указанной папки календаря

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | Папка для поиска встреч. |
| рекурсивный | boolean | Указывает, является ли список рекурсивным или нет. |

**Returns:**
com.aspose.email.Appointment[] - Возвращает массив встреч
### listAppointments(String folderUri, MailQuery query) {#listAppointments-java.lang.String-com.aspose.email.MailQuery-}
```
public abstract Appointment[] listAppointments(String folderUri, MailQuery query)
```


Получает список встреч для указанной папки календаря

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | Папка для поиска встреч. |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) который представляет критерии поиска встреч. |

**Returns:**
com.aspose.email.Appointment[] - Возвращает массив встреч
### listAppointments(String folderUri, MailQuery query, boolean recursive) {#listAppointments-java.lang.String-com.aspose.email.MailQuery-boolean-}
```
public abstract Appointment[] listAppointments(String folderUri, MailQuery query, boolean recursive)
```


Получает список встреч для указанной папки календаря

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | Папка для поиска встреч. |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) который представляет критерии поиска встреч. |
| рекурсивный | boolean | Указывает, является ли список рекурсивным или нет. |

**Returns:**
com.aspose.email.Appointment[] - Возвращает массив встреч
### listAppointmentsByPage(MailQuery query, int itemsPerPage) {#listAppointmentsByPage-com.aspose.email.MailQuery-int-}
```
public abstract AppointmentPageInfo listAppointmentsByPage(MailQuery query, int itemsPerPage)
```


Получает страницу с встречами для папки календаря

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) который представляет критерии поиска встреч. |
| itemsPerPage | int | Количество элементов на странице |

**Returns:**
[AppointmentPageInfo](../../com.aspose.email/appointmentpageinfo) - Returns page with appointments
### listAppointmentsByPage(MailQuery query, int itemsPerPage, int itemOffset) {#listAppointmentsByPage-com.aspose.email.MailQuery-int-int-}
```
public abstract AppointmentPageInfo listAppointmentsByPage(MailQuery query, int itemsPerPage, int itemOffset)
```


Получает страницу с встречами для папки календаря

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) который представляет критерии поиска встреч. |
| itemsPerPage | int | Количество элементов на странице |
| itemOffset | int | Смещение следующего элемента в представлении |

**Returns:**
[AppointmentPageInfo](../../com.aspose.email/appointmentpageinfo) - Returns page with appointments
### listAppointmentsByPage(int itemsPerPage) {#listAppointmentsByPage-int-}
```
public abstract AppointmentPageInfo listAppointmentsByPage(int itemsPerPage)
```


Получает страницу с встречами для папки календаря

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| itemsPerPage | int | Количество элементов на странице |

**Returns:**
[AppointmentPageInfo](../../com.aspose.email/appointmentpageinfo) - Returns page with appointments
### listAppointmentsByPage(int itemsPerPage, int itemOffset) {#listAppointmentsByPage-int-int-}
```
public abstract AppointmentPageInfo listAppointmentsByPage(int itemsPerPage, int itemOffset)
```


Получает страницу с встречами для папки календаря

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| itemsPerPage | int | Количество элементов на странице |
| itemOffset | int | Смещение следующего элемента в представлении |

**Returns:**
[AppointmentPageInfo](../../com.aspose.email/appointmentpageinfo) - Returns page with appointments
### listAppointmentsByPage(String folderUri, MailQuery query, int itemsPerPage) {#listAppointmentsByPage-java.lang.String-com.aspose.email.MailQuery-int-}
```
public abstract AppointmentPageInfo listAppointmentsByPage(String folderUri, MailQuery query, int itemsPerPage)
```


Получает страницу с встречами для указанной папки календаря

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | Папка для поиска встреч. |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) который представляет критерии поиска встреч. |
| itemsPerPage | int | Количество элементов на странице |

**Returns:**
[AppointmentPageInfo](../../com.aspose.email/appointmentpageinfo) - Returns page with appointments
### listAppointmentsByPage(String folderUri, MailQuery query, int itemsPerPage, int itemOffset) {#listAppointmentsByPage-java.lang.String-com.aspose.email.MailQuery-int-int-}
```
public abstract AppointmentPageInfo listAppointmentsByPage(String folderUri, MailQuery query, int itemsPerPage, int itemOffset)
```


Получает страницу с встречами для указанной папки календаря

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | Папка для поиска встреч. |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) который представляет критерии поиска встреч. |
| itemsPerPage | int | Количество элементов на странице |
| itemOffset | int | Смещение следующего элемента в представлении |

**Returns:**
[AppointmentPageInfo](../../com.aspose.email/appointmentpageinfo) - Returns page with appointments
### listAppointmentsByPage(String folderUri, int itemsPerPage) {#listAppointmentsByPage-java.lang.String-int-}
```
public abstract AppointmentPageInfo listAppointmentsByPage(String folderUri, int itemsPerPage)
```


Получает страницу с встречами для указанной папки календаря

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | Папка для поиска встреч. |
| itemsPerPage | int | Количество элементов на странице |

**Returns:**
[AppointmentPageInfo](../../com.aspose.email/appointmentpageinfo) - Returns collection of appointments
### listAppointmentsByPage(String folderUri, int itemsPerPage, int itemOffset) {#listAppointmentsByPage-java.lang.String-int-int-}
```
public abstract AppointmentPageInfo listAppointmentsByPage(String folderUri, int itemsPerPage, int itemOffset)
```


Получает страницу с встречами для указанной папки календаря

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | Папка для поиска встреч. |
| itemsPerPage | int | Количество элементов на странице |
| itemOffset | int | Смещение следующего элемента в представлении |

**Returns:**
[AppointmentPageInfo](../../com.aspose.email/appointmentpageinfo) - Returns page with appointments
### listContacts(String folderUri) {#listContacts-java.lang.String-}
```
public abstract MapiContact[] listContacts(String folderUri)
```


Выводит список контактов, находящихся в указанной папке на сервере

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | URI папки |

**Returns:**
com.aspose.email.MapiContact[] - Массив прочитанных [MapiContact](../../com.aspose.email/mapicontact), который представляет контактную информацию
### listContacts(String folderUri, Iterable<PropertyDescriptor> mapiProperties) {#listContacts-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract MapiContact[] listContacts(String folderUri, Iterable<PropertyDescriptor> mapiProperties)
```


Выводит список контактов, находящихся в указанной папке на сервере

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | Папка для поиска контактов |
| mapiProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | Необходимые дополнительные свойства mapi |

**Returns:**
com.aspose.email.MapiContact[] - Массив прочитанных [MapiContact](../../com.aspose.email/mapicontact), который представляет контактную информацию
### listDelegates(String mailbox) {#listDelegates-java.lang.String-}
```
public abstract ExchangeDelegateUserCollection listDelegates(String mailbox)
```


Перечисляет пользователей, которым предоставлен доступ к указанному почтовому ящику.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| почтовый ящик | java.lang.String | Почтовый ящик. |

**Returns:**
[ExchangeDelegateUserCollection](../../com.aspose.email/exchangedelegateusercollection) - A [ExchangeDelegateUserCollection](../../com.aspose.email/exchangedelegateusercollection) representing the delegate users.
### listDistributionLists() {#listDistributionLists--}
```
public abstract ExchangeDistributionList[] listDistributionLists()
```


Вывести список приватных списков рассылки.

**Returns:**
com.aspose.email.ExchangeDistributionList[] - Массив [ExchangeDistributionList](../../com.aspose.email/exchangedistributionlist), который представляет информацию о списке рассылки.
### listItems(String folder) {#listItems-java.lang.String-}
```
public abstract String[] listItems(String folder)
```


Получить список URI элементов в указанной папке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | папка для поиска элементов |

**Returns:**
java.lang.String[] - Возвращает список URI элементов
### listItems(String folder, MailQuery query) {#listItems-java.lang.String-com.aspose.email.MailQuery-}
```
public abstract String[] listItems(String folder, MailQuery query)
```


Получить список URI элементов в указанной папке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | папка для поиска элементов |
| query | [MailQuery](../../com.aspose.email/mailquery) | Дополнительные условия для выбора элементов |

**Returns:**
java.lang.String[] - Возвращает список URI элементов
### listItems(String folder, MailQuery query, boolean recursive) {#listItems-java.lang.String-com.aspose.email.MailQuery-boolean-}
```
public abstract String[] listItems(String folder, MailQuery query, boolean recursive)
```


Получить список URI элементов в указанной папке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | папка для поиска элементов |
| query | [MailQuery](../../com.aspose.email/mailquery) | Дополнительные условия для выбора элементов |
| рекурсивный | boolean | Указывает, должен ли запрос быть рекурсивным. |

**Returns:**
java.lang.String[] - Возвращает список URI элементов
### listItems(String mailbox, String folder) {#listItems-java.lang.String-java.lang.String-}
```
public abstract String[] listItems(String mailbox, String folder)
```


Получить список URI элементов в указанной папке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| почтовый ящик | java.lang.String | Почтовый ящик, используемый для инициализации класса идентификатора папки. |
| folder | java.lang.String | папка для поиска элементов |

**Returns:**
java.lang.String[] - Возвращает список URI элементов
### listItems(String mailbox, String folder, MailQuery query) {#listItems-java.lang.String-java.lang.String-com.aspose.email.MailQuery-}
```
public abstract String[] listItems(String mailbox, String folder, MailQuery query)
```


Получить список URI элементов в указанной папке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| почтовый ящик | java.lang.String | Почтовый ящик, используемый для инициализации класса идентификатора папки. |
| folder | java.lang.String | папка для поиска элементов |
| query | [MailQuery](../../com.aspose.email/mailquery) | Дополнительные условия для выбора элементов |

**Returns:**
java.lang.String[] - Возвращает список URI элементов
### listItems(String mailbox, String folder, MailQuery query, boolean recursive) {#listItems-java.lang.String-java.lang.String-com.aspose.email.MailQuery-boolean-}
```
public abstract String[] listItems(String mailbox, String folder, MailQuery query, boolean recursive)
```


Получить список URI элементов в указанной папке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| почтовый ящик | java.lang.String | Почтовый ящик, используемый для инициализации класса идентификатора папки. |
| folder | java.lang.String | папка для поиска элементов |
| query | [MailQuery](../../com.aspose.email/mailquery) | Дополнительные условия для выбора элементов |
| рекурсивный | boolean | Указывает, должен ли запрос быть рекурсивным. |

**Returns:**
java.lang.String[] - Возвращает список URI элементов
### listMailboxes() {#listMailboxes--}
```
public abstract MapiContactCollection listMailboxes()
```


Перечисляет почтовые ящики.

**Returns:**
[MapiContactCollection](../../com.aspose.email/mapicontactcollection) - A [MapiContactCollection](../../com.aspose.email/mapicontactcollection) that represents contact information.
### listMailboxes(String filter) {#listMailboxes-java.lang.String-}
```
public abstract MapiContactCollection listMailboxes(String filter)
```


Обратите внимание, этот переопределённый метод работает с Exchange Server 2013 и выше. Выводит список почтовых ящиков.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| filter | java.lang.String | строка фильтра |

**Returns:**
[MapiContactCollection](../../com.aspose.email/mapicontactcollection) - A [MapiContactCollection](../../com.aspose.email/mapicontactcollection) that represents contact information.
### listMessages() {#listMessages--}
```
public abstract ExchangeMessageInfoCollection listMessages()
```


Вывести сообщения в папке Входящие.

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) from inbox folder.
### listMessages(Iterable<String> iDs) {#listMessages-java.lang.Iterable-java.lang.String--}
```
public abstract ExchangeMessageInfoCollection listMessages(Iterable<String> iDs)
```


Вывести сообщения в указанной папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| iDs | java.lang.Iterable<java.lang.String> | Перечисление идентификаторов сообщений |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages with.
### listMessages(String folder) {#listMessages-java.lang.String-}
```
public abstract ExchangeMessageInfoCollection listMessages(String folder)
```


Перечисляет сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка. |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - A [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection)
### listMessages(String folder, boolean recursive) {#listMessages-java.lang.String-boolean-}
```
public abstract ExchangeMessageInfoCollection listMessages(String folder, boolean recursive)
```


Вывести сообщения в указанной папке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка для поиска сообщений |
| рекурсивный | boolean | Указывает, выполняется ли рекурсивный вывод |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder
### listMessages(String folder, MailQuery query) {#listMessages-java.lang.String-com.aspose.email.MailQuery-}
```
public abstract ExchangeMessageInfoCollection listMessages(String folder, MailQuery query)
```


Вывести сообщения в указанной папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка, в которой производится поиск сообщений. |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery), представляющий критерии поиска сообщений. |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder.
### listMessages(String folder, MailQuery query, boolean recursive) {#listMessages-java.lang.String-com.aspose.email.MailQuery-boolean-}
```
public abstract ExchangeMessageInfoCollection listMessages(String folder, MailQuery query, boolean recursive)
```


Вывести сообщения в указанной папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка, в которой производится поиск сообщений. |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery), представляющий критерии поиска сообщений. |
| рекурсивный | boolean | Указывает, является ли список рекурсивным или нет. |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder.
### listMessages(String folder, int maxNumberOfMessages) {#listMessages-java.lang.String-int-}
```
public abstract ExchangeMessageInfoCollection listMessages(String folder, int maxNumberOfMessages)
```


Перечисляет сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка. |
| maxNumberOfMessages | int | Максимальное количество сообщений |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - A [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection)
### listMessages(String folder, int maxNumberOfMessages, MailQuery query) {#listMessages-java.lang.String-int-com.aspose.email.MailQuery-}
```
public abstract ExchangeMessageInfoCollection listMessages(String folder, int maxNumberOfMessages, MailQuery query)
```


Вывести сообщения в указанной папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка, в которой производится поиск сообщений. |
| maxNumberOfMessages | int | Максимальное количество сообщений. |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery), представляющий критерии поиска сообщений. |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder.
### listMessages(String folder, int maxNumberOfMessages, MailQuery query, boolean recursive) {#listMessages-java.lang.String-int-com.aspose.email.MailQuery-boolean-}
```
public abstract ExchangeMessageInfoCollection listMessages(String folder, int maxNumberOfMessages, MailQuery query, boolean recursive)
```


Вывести сообщения в указанной папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка, в которой производится поиск сообщений. |
| maxNumberOfMessages | int | Максимальное количество сообщений. |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery), представляющий критерии поиска сообщений. |
| рекурсивный | boolean | Указывает, является ли список рекурсивным или нет. |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder.
### listMessages(String mailbox, String folder, boolean recursive) {#listMessages-java.lang.String-java.lang.String-boolean-}
```
public abstract ExchangeMessageInfoCollection listMessages(String mailbox, String folder, boolean recursive)
```


Вывести сообщения в указанной папке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| почтовый ящик | java.lang.String | Почтовый ящик, используемый для инициализации класса идентификатора папки. |
| folder | java.lang.String | Папка для поиска сообщений |
| рекурсивный | boolean | Указывает, выполняется ли рекурсивный вывод |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder
### listMessages(String mailbox, String folder, MailQuery query) {#listMessages-java.lang.String-java.lang.String-com.aspose.email.MailQuery-}
```
public abstract ExchangeMessageInfoCollection listMessages(String mailbox, String folder, MailQuery query)
```


Вывести сообщения в указанной папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| почтовый ящик | java.lang.String | Почтовый ящик, используемый для инициализации класса идентификатора папки. |
| folder | java.lang.String | Папка, в которой производится поиск сообщений. |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery), представляющий критерии поиска сообщений. |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder.
### listMessagesByMaxNumberOfMessages(String folder, int maxNumberOfMessages) {#listMessagesByMaxNumberOfMessages-java.lang.String-int-}
```
public abstract ExchangeMessageInfoCollection listMessagesByMaxNumberOfMessages(String folder, int maxNumberOfMessages)
```


Перечисляет сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка. |
| maxNumberOfMessages | int | Максимальное количество сообщений |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - A [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection)
### listMessagesByOption(String folder, int options) {#listMessagesByOption-java.lang.String-int-}
```
public abstract ExchangeMessageInfoCollection listMessagesByOption(String folder, int options)
```


Перечисляет сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка. |
| options | int | Указывает настройки листинга |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - A [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection)
### listMessagesByOption(String folder, int maxNumberOfMessages, int options) {#listMessagesByOption-java.lang.String-int-int-}
```
public abstract ExchangeMessageInfoCollection listMessagesByOption(String folder, int maxNumberOfMessages, int options)
```


Перечисляет сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка. |
| maxNumberOfMessages | int | Максимальное количество сообщений |
| options | int | Указывает настройки листинга |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - A  ExchangeMessageInfoCollection 
### listMessagesByPage(String folder, MailQuery query, int itemsPerPage) {#listMessagesByPage-java.lang.String-com.aspose.email.MailQuery-int-}
```
public abstract ExchangeMessagePageInfo listMessagesByPage(String folder, MailQuery query, int itemsPerPage)
```


Вывести сообщения в указанной папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка, в которой производится поиск сообщений. |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery), представляющий критерии поиска. |
| itemsPerPage | int | Количество элементов на странице |

**Returns:**
[ExchangeMessagePageInfo](../../com.aspose.email/exchangemessagepageinfo) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder.
### listMessagesByPage(String folder, MailQuery query, int itemsPerPage, int offset) {#listMessagesByPage-java.lang.String-com.aspose.email.MailQuery-int-int-}
```
public abstract ExchangeMessagePageInfo listMessagesByPage(String folder, MailQuery query, int itemsPerPage, int offset)
```


Вывести сообщения в указанной папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка, в которой производится поиск сообщений. |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery), представляющий критерии поиска. |
| itemsPerPage | int | Количество элементов на странице |
| offset | int | Смещение следующей страницы в представлении |

**Returns:**
[ExchangeMessagePageInfo](../../com.aspose.email/exchangemessagepageinfo) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder.
### listMessagesByPage(String folder, PageInfo pageInfo) {#listMessagesByPage-java.lang.String-com.aspose.email.PageInfo-}
```
public abstract ExchangeMessagePageInfo listMessagesByPage(String folder, PageInfo pageInfo)
```


Вывести сообщения в указанной папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка, в которой производится поиск сообщений. |
| pageInfo | [PageInfo](../../com.aspose.email/pageinfo) | Информация о странице |

**Returns:**
[ExchangeMessagePageInfo](../../com.aspose.email/exchangemessagepageinfo) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder.
### listMessagesByPage(String folder, PageInfo pageInfo, int options) {#listMessagesByPage-java.lang.String-com.aspose.email.PageInfo-int-}
```
public abstract ExchangeMessagePageInfo listMessagesByPage(String folder, PageInfo pageInfo, int options)
```


Вывести сообщения в указанной папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка, в которой производится поиск сообщений. |
| pageInfo | [PageInfo](../../com.aspose.email/pageinfo) | Информация о странице |
| options | int | Указывает настройки листинга |

**Returns:**
[ExchangeMessagePageInfo](../../com.aspose.email/exchangemessagepageinfo) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder.
### listMessagesByPage(String folder, int itemsPerPage) {#listMessagesByPage-java.lang.String-int-}
```
public abstract ExchangeMessagePageInfo listMessagesByPage(String folder, int itemsPerPage)
```


Вывести сообщения в указанной папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка, в которой производится поиск сообщений. |
| itemsPerPage | int | Количество элементов на странице |

**Returns:**
[ExchangeMessagePageInfo](../../com.aspose.email/exchangemessagepageinfo) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder.
### listMessagesByPage(String folder, int itemsPerPage, int offset) {#listMessagesByPage-java.lang.String-int-int-}
```
public abstract ExchangeMessagePageInfo listMessagesByPage(String folder, int itemsPerPage, int offset)
```


Вывести сообщения в указанной папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка, в которой производится поиск сообщений. |
| itemsPerPage | int | Количество элементов на странице |
| offset | int | Смещение следующей страницы в представлении |

**Returns:**
[ExchangeMessagePageInfo](../../com.aspose.email/exchangemessagepageinfo) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder.
### listMessagesByPage(String folder, int itemsPerPage, int pageOffset, int options) {#listMessagesByPage-java.lang.String-int-int-int-}
```
public abstract ExchangeMessagePageInfo listMessagesByPage(String folder, int itemsPerPage, int pageOffset, int options)
```


Вывести сообщения в указанной папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка, в которой производится поиск сообщений. |
| itemsPerPage | int | Количество элементов на странице |
| pageOffset | int | Смещение следующего элемента в представлении |
| options | int | Указывает настройки листинга |

**Returns:**
[ExchangeMessagePageInfo](../../com.aspose.email/exchangemessagepageinfo) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder.
### listMessagesByPropertyDescriptor(String folder, int options, Iterable<PropertyDescriptor> extendedProperties) {#listMessagesByPropertyDescriptor-java.lang.String-int-java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract ExchangeMessageInfoCollection listMessagesByPropertyDescriptor(String folder, int options, Iterable<PropertyDescriptor> extendedProperties)
```


Вывести сообщения в указанной папке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка для поиска сообщений |
| options | int | Указывает настройки листинга |
| extendedProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | Расширенные свойства полученных сообщений |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder
### listMessagesFromPublicFolder(ExchangeFolderInfo folder) {#listMessagesFromPublicFolder-com.aspose.email.ExchangeFolderInfo-}
```
public abstract ExchangeMessageInfoCollection listMessagesFromPublicFolder(ExchangeFolderInfo folder)
```


Получить коллекцию сообщений из публичной папки

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | [ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) | [ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo), представляющий информацию о папке |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder
### listMessagesFromPublicFolder(String folderUri) {#listMessagesFromPublicFolder-java.lang.String-}
```
public abstract ExchangeMessageInfoCollection listMessagesFromPublicFolder(String folderUri)
```


Получить коллекцию сообщений из публичной папки

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | URI папки |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder
### listPublicFolders() {#listPublicFolders--}
```
public abstract ExchangeFolderInfoCollection listPublicFolders()
```


Получает коллекцию публичных папок из корневой публичной папки

**Returns:**
[ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) - [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) that contains subfolders from the root public folder
### listSubFolders(ExchangeFolderInfo parentFolder) {#listSubFolders-com.aspose.email.ExchangeFolderInfo-}
```
public abstract ExchangeFolderInfoCollection listSubFolders(ExchangeFolderInfo parentFolder)
```


Получает коллекцию дочерних публичных папок из родительской

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolder | [ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) | Родительский [ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) |

**Returns:**
[ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) - [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) that contains subfolders from the parent folder
### listSubFolders(String parentFolderUri) {#listSubFolders-java.lang.String-}
```
public abstract ExchangeFolderInfoCollection listSubFolders(String parentFolderUri)
```


Получает коллекцию дочерних папок из родительской

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderUri | java.lang.String | URI родительской папки |

**Returns:**
[ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) - [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) that contains subfolders from the parent folder
### listSubFolders(String mailbox, String parentFolderUri) {#listSubFolders-java.lang.String-java.lang.String-}
```
public abstract ExchangeFolderInfoCollection listSubFolders(String mailbox, String parentFolderUri)
```


Получает коллекцию дочерних папок из родительской

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| почтовый ящик | java.lang.String | Почтовый ящик, используемый для инициализации класса идентификатора папки. |
| parentFolderUri | java.lang.String | Родительская папка |

**Returns:**
[ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) - [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) that contains subfolders from the parent folder
### listSubFoldersByPage(String parentFolderUri, PageInfo page) {#listSubFoldersByPage-java.lang.String-com.aspose.email.PageInfo-}
```
public abstract ExchangeFolderPageInfo listSubFoldersByPage(String parentFolderUri, PageInfo page)
```


Ищет указанную папку в заданной родительской папке с постраничным выводом. Метод поддерживает постраничный вывод.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderUri | java.lang.String | URI родительской папки |
| page | [PageInfo](../../com.aspose.email/pageinfo) | Информация о странице |

**Returns:**
[ExchangeFolderPageInfo](../../com.aspose.email/exchangefolderpageinfo) - A [ExchangeFolderPageInfo](../../com.aspose.email/exchangefolderpageinfo) containing the found folder if folder name is specified; otherwise, returns all subfolders
### listSubFoldersByPage(String parentFolderUri, int itemsPerPage) {#listSubFoldersByPage-java.lang.String-int-}
```
public abstract ExchangeFolderPageInfo listSubFoldersByPage(String parentFolderUri, int itemsPerPage)
```


Ищет указанную папку в заданной родительской папке с постраничным выводом. Метод поддерживает постраничный вывод. Вызывается впервые в цикле постраничного вывода.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderUri | java.lang.String | URI родительской папки |
| itemsPerPage | int | Количество папок на странице |

**Returns:**
[ExchangeFolderPageInfo](../../com.aspose.email/exchangefolderpageinfo) - A [ExchangeFolderPageInfo](../../com.aspose.email/exchangefolderpageinfo) containing the found folder if folder name is specified; otherwise, returns all subfolders
### listSubFoldersByPage(String parentFolderUri, int itemsPerPage, int pageOffset) {#listSubFoldersByPage-java.lang.String-int-int-}
```
public abstract ExchangeFolderPageInfo listSubFoldersByPage(String parentFolderUri, int itemsPerPage, int pageOffset)
```


Ищет указанную папку в заданной родительской папке с постраничным выводом. Метод поддерживает постраничный вывод.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderUri | java.lang.String | URI родительской папки |
| itemsPerPage | int | Количество папок на странице |
| pageOffset | int | Смещение следующего элемента в представлении |

**Returns:**
[ExchangeFolderPageInfo](../../com.aspose.email/exchangefolderpageinfo) - A [ExchangeFolderPageInfo](../../com.aspose.email/exchangefolderpageinfo) containing the found folder if folder name is specified; otherwise, returns all subfolders
### listTasks() {#listTasks--}
```
public abstract TaskCollection listTasks()
```


Получает списки задач Exchange для папки по умолчанию.

**Returns:**
[TaskCollection](../../com.aspose.email/taskcollection) - Tasks collection
### listTasks(String folder) {#listTasks-java.lang.String-}
```
public abstract TaskCollection listTasks(String folder)
```


Получает списки задач Exchange.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка задач |

**Returns:**
[TaskCollection](../../com.aspose.email/taskcollection) - Tasks collection
### listTasks(String folder, MailQuery query) {#listTasks-java.lang.String-com.aspose.email.MailQuery-}
```
public abstract TaskCollection listTasks(String folder, MailQuery query)
```


Получает списки задач Exchange.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка задач |
| query | [MailQuery](../../com.aspose.email/mailquery) | Запрос почты |

**Returns:**
[TaskCollection](../../com.aspose.email/taskcollection) - Tasks collection
### listTasks(String folder, int maxNumberOfItems) {#listTasks-java.lang.String-int-}
```
public abstract TaskCollection listTasks(String folder, int maxNumberOfItems)
```


Получает списки задач Exchange.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка задач |
| maxNumberOfItems | int | Максимальное количество элементов |

**Returns:**
[TaskCollection](../../com.aspose.email/taskcollection) - Tasks collection
### listTasks(String folder, int maxNumberOfItems, MailQuery query) {#listTasks-java.lang.String-int-com.aspose.email.MailQuery-}
```
public abstract TaskCollection listTasks(String folder, int maxNumberOfItems, MailQuery query)
```


Получает списки задач Exchange.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка задач |
| maxNumberOfItems | int | Максимальное количество элементов |
| query | [MailQuery](../../com.aspose.email/mailquery) | Запрос почты |

**Returns:**
[TaskCollection](../../com.aspose.email/taskcollection) - Tasks collection
### listTasks(String folder, int maxNumberOfItems, MailQuery query, boolean recursive) {#listTasks-java.lang.String-int-com.aspose.email.MailQuery-boolean-}
```
public abstract TaskCollection listTasks(String folder, int maxNumberOfItems, MailQuery query, boolean recursive)
```


Получает списки задач Exchange.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка задач |
| maxNumberOfItems | int | Максимальное количество элементов |
| query | [MailQuery](../../com.aspose.email/mailquery) | Запрос почты |
| рекурсивный | boolean | Получать задачи рекурсивно |

**Returns:**
[TaskCollection](../../com.aspose.email/taskcollection) - Tasks collection
### loadContactPhoto(ContactPhoto photo) {#loadContactPhoto-com.aspose.email.ContactPhoto-}
```
public abstract void loadContactPhoto(ContactPhoto photo)
```


Загружает двоичные данные фотографии контакта

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| photo | [ContactPhoto](../../com.aspose.email/contactphoto) | фотография контакта |

### mailDisablePublicFolder(String folderUri) {#mailDisablePublicFolder-java.lang.String-}
```
public abstract void mailDisablePublicFolder(String folderUri)
```


Отключить почту в публичной папке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | URI папки |

### mailEnablePublicFolder(String folderUri) {#mailEnablePublicFolder-java.lang.String-}
```
public abstract void mailEnablePublicFolder(String folderUri)
```


Включить почту в публичной папке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | URI папки |

### markAllItems(boolean read, boolean suppressReadReceipts, Iterable<String> folderIds) {#markAllItems-boolean-boolean-java.lang.Iterable-java.lang.String--}
```
public abstract void markAllItems(boolean read, boolean suppressReadReceipts, Iterable<String> folderIds)
```


Помечает все элементы в указанных папках.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| прочитать | boolean | Устанавливает состояние прочитано/непрочитано для сообщений в указанной папке. True, чтобы пометить сообщения в папке как прочитанные. False, чтобы пометить сообщения как непрочитанные. |
| suppressReadReceipts | boolean | True, чтобы подавлять отправку уведомлений о прочтении сообщений; иначе false. |
| folderIds | java.lang.Iterable<java.lang.String> | Список URI папок для обработки. |

### markAllItems(boolean read, boolean suppressReadReceipts, String[] folderIds) {#markAllItems-boolean-boolean-java.lang.String...-}
```
public abstract void markAllItems(boolean read, boolean suppressReadReceipts, String[] folderIds)
```


Помечает все элементы в указанных папках.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| прочитать | boolean | Устанавливает состояние прочитано/непрочитано для сообщений в указанной папке. True, чтобы пометить сообщения в папке как прочитанные. False, чтобы пометить сообщения как непрочитанные. |
| suppressReadReceipts | boolean | True, чтобы подавлять отправку уведомлений о прочтении сообщений; иначе false. |
| folderIds | java.lang.String[] | Список URI папок для обработки. |

### markAllItems(boolean read, String[] folderIds) {#markAllItems-boolean-java.lang.String...-}
```
public abstract void markAllItems(boolean read, String[] folderIds)
```


Помечает все элементы в указанных папках.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| прочитать | boolean | Устанавливает состояние прочитано/непрочитано для сообщений в указанной папке. True, чтобы пометить сообщения в папке как прочитанные. False, чтобы пометить сообщения как непрочитанные. |
| folderIds | java.lang.String[] | Список URI папок для обработки. |

### markAllItemsAsRead() {#markAllItemsAsRead--}
```
public abstract void markAllItemsAsRead()
```


Помечает все элементы во входящей папке как прочитанные без подтверждений.

### markAllItemsAsRead(Iterable<String> folderIds) {#markAllItemsAsRead-java.lang.Iterable-java.lang.String--}
```
public abstract void markAllItemsAsRead(Iterable<String> folderIds)
```


Помечает все элементы в указанных папках как прочитанные без подтверждений.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderIds | java.lang.Iterable<java.lang.String> | Список URI папок для обработки. |

### markAllItemsAsRead(String[] folderIds) {#markAllItemsAsRead-java.lang.String...-}
```
public abstract void markAllItemsAsRead(String[] folderIds)
```


Помечает все элементы в указанных папках как прочитанные без подтверждений.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderIds | java.lang.String[] | Список URI папок для обработки. |

### markAllItemsAsUnread() {#markAllItemsAsUnread--}
```
public abstract void markAllItemsAsUnread()
```


Помечает все элементы во входящей папке как непрочитанные.

### markAllItemsAsUnread(Iterable<String> folderIds) {#markAllItemsAsUnread-java.lang.Iterable-java.lang.String--}
```
public abstract void markAllItemsAsUnread(Iterable<String> folderIds)
```


Помечает все элементы в указанных папках как непрочитанные.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderIds | java.lang.Iterable<java.lang.String> | Список URI папок для обработки. |

### markAllItemsAsUnread(String[] folderIds) {#markAllItemsAsUnread-java.lang.String...-}
```
public abstract void markAllItemsAsUnread(String[] folderIds)
```


Помечает все элементы в указанных папках как непрочитанные.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderIds | java.lang.String[] | Список URI папок для обработки. |

### markAsJunk(boolean isJunk, boolean moveItem, Iterable<String> messageUriEn) {#markAsJunk-boolean-boolean-java.lang.Iterable-java.lang.String--}
```
public abstract String[] markAsJunk(boolean isJunk, boolean moveItem, Iterable<String> messageUriEn)
```


Метод **MarkAsJunk** перемещает сообщения электронной почты в папку спама и блокирует отправителя сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| isJunk | boolean | Указывает, помечены ли сообщения как спам. Если значение true, отправитель сообщения добавляется в черный список. Если значение false, отправитель сообщения удаляется из черного списка. |
| moveItem | boolean | Указывает, перемещены ли сообщения в папку спама. |
| messageUriEn | java.lang.Iterable<java.lang.String> | Перечисление URI сообщений |

**Returns:**
java.lang.String[] - Возвращает массив идентификаторов сообщений, которые перемещены в папку спама.
### markAsJunk(boolean isJunk, boolean moveItem, Iterable<String> messageUriEn, String[][] movedMessageIds, String[][] failedMessageIds, String[][] errorMessages) {#markAsJunk-boolean-boolean-java.lang.Iterable-java.lang.String--java.lang.String-----java.lang.String-----java.lang.String-----}
```
public abstract void markAsJunk(boolean isJunk, boolean moveItem, Iterable<String> messageUriEn, String[][] movedMessageIds, String[][] failedMessageIds, String[][] errorMessages)
```


Метод **MarkAsJunk** перемещает сообщения электронной почты в папку спама и блокирует отправителя сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| isJunk | boolean | Указывает, помечены ли сообщения как спам. Если значение true, отправитель сообщения добавляется в черный список. Если значение false, отправитель сообщения удаляется из черного списка. |
| moveItem | boolean | Указывает, перемещены ли сообщения в папку спама. |
| messageUriEn | java.lang.Iterable<java.lang.String> | Перечисление URI сообщений |
| movedMessageIds | java.lang.String[][] | Возвращает массив идентификаторов сообщений, которые перемещены в папку спама. |
| failedMessageIds | java.lang.String[][] | Возвращает массив идентификаторов сообщений, которые не были перемещены в папку спама. |
| errorMessages | java.lang.String[][] | Сообщения об ошибках для неудачных операций |

### markAsJunk(boolean isJunk, boolean moveItem, String[] messageUriEn) {#markAsJunk-boolean-boolean-java.lang.String...-}
```
public abstract String[] markAsJunk(boolean isJunk, boolean moveItem, String[] messageUriEn)
```


Метод **MarkAsJunk** перемещает сообщения электронной почты в папку спама и блокирует отправителя сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| isJunk | boolean | Указывает, помечены ли сообщения как спам. Если значение true, отправитель сообщения добавляется в черный список. Если значение false, отправитель сообщения удаляется из черного списка. |
| moveItem | boolean | Указывает, перемещены ли сообщения в папку спама. |
| messageUriEn | java.lang.String[] | Массив URI сообщений |

**Returns:**
java.lang.String[] - Возвращает массив идентификаторов сообщений, которые перемещены в папку спама.
### markAsJunk(boolean isJunk, Iterable<String> messageUriEn) {#markAsJunk-boolean-java.lang.Iterable-java.lang.String--}
```
public abstract String[] markAsJunk(boolean isJunk, Iterable<String> messageUriEn)
```


Метод **MarkAsJunk** перемещает сообщения электронной почты в папку спама и блокирует отправителя сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| isJunk | boolean | Указывает, помечены ли сообщения как спам. Если значение true, отправитель сообщения добавляется в черный список. Если значение false, отправитель сообщения удаляется из черного списка. |
| messageUriEn | java.lang.Iterable<java.lang.String> | Перечисление URI сообщений |

**Returns:**
java.lang.String[] - Возвращает идентификатор элемента сообщения, помеченного как спам.
### markAsJunk(boolean isJunk, String[] messageUriEn) {#markAsJunk-boolean-java.lang.String...-}
```
public abstract String[] markAsJunk(boolean isJunk, String[] messageUriEn)
```


Метод **MarkAsJunk** перемещает сообщения электронной почты в папку спама и блокирует отправителя сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| isJunk | boolean | Указывает, помечены ли сообщения как спам. Если значение true, отправитель сообщения добавляется в черный список. Если значение false, отправитель сообщения удаляется из черного списка. |
| messageUriEn | java.lang.String[] | Массив URI сообщений |

**Returns:**
java.lang.String[] - Возвращает массив идентификаторов сообщений, которые перемещены в папку спама.
### moveConversationItems(String conversationId, String destinationFolderId) {#moveConversationItems-java.lang.String-java.lang.String-}
```
public abstract void moveConversationItems(String conversationId, String destinationFolderId)
```


Перемещает элементы беседы в указанную целевую папку

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| conversationId | java.lang.String | Идентификатор беседы для удаления |
| destinationFolderId | java.lang.String | Идентификатор папки, в которую перемещать элементы |

### moveConversationItems(String conversationId, String contextFolderId, String destinationFolderId) {#moveConversationItems-java.lang.String-java.lang.String-java.lang.String-}
```
public abstract void moveConversationItems(String conversationId, String contextFolderId, String destinationFolderId)
```


Перемещает элементы беседы, находящиеся в указанной папке, в указанную целевую папку

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| conversationId | java.lang.String | Идентификатор беседы для перемещения |
| contextFolderId | java.lang.String | Идентификатор папки, из которой перемещаются элементы беседы. Примечание: если он установлен в null (или пустой), будут перемещены все элементы беседы |
| destinationFolderId | java.lang.String | Идентификатор папки, в которую перемещать элементы |

### moveItem(String itemUri, String destinationFolderUri) {#moveItem-java.lang.String-java.lang.String-}
```
public abstract String moveItem(String itemUri, String destinationFolderUri)
```


Перемещает элемент в указанную папку

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| itemUri | java.lang.String | URI элемента |
| destinationFolderUri | java.lang.String | URI целевой папки |

**Returns:**
java.lang.String — URI перемещённого сообщения
### playOnPhone(String messageId, String dialString) {#playOnPhone-java.lang.String-java.lang.String-}
```
public abstract String playOnPhone(String messageId, String dialString)
```


Операция **PlayOnPhone** инициирует исходящий звонок и воспроизводит сообщение по телефону.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageId | java.lang.String | Указывает идентификатор сообщения. |
| dialString | java.lang.String | Указывает телефон для воспроизведения сообщения. |

**Returns:**
java.lang.String — Возвращает идентификатор телефонного звонка
### removeHeader(String name) {#removeHeader-java.lang.String-}
```
public abstract void removeHeader(String name)
```


Удалить WebHeader из WebHeaderCollection в запросе EWS.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя заголовка |

### reply(MailMessage message, ExchangeMessageInfo referencedMessage) {#reply-com.aspose.email.MailMessage-com.aspose.email.ExchangeMessageInfo-}
```
public abstract void reply(MailMessage message, ExchangeMessageInfo referencedMessage)
```


Ответить на сообщение отправителя.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Объект [MailMessage](../../com.aspose.email/mailmessage), представляющий заранее составленное сообщение‑ответ. |
| referencedMessage | [ExchangeMessageInfo](../../com.aspose.email/exchangemessageinfo) | The [ExchangeMessageInfo](../../com.aspose.email/exchangemessageinfo) представляющий оригинальное сообщение. |

### reply(MailMessage message, String referencedUri) {#reply-com.aspose.email.MailMessage-java.lang.String-}
```
public abstract void reply(MailMessage message, String referencedUri)
```


Ответить на сообщение отправителя.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Объект [MailMessage](../../com.aspose.email/mailmessage), представляющий заранее составленное сообщение‑ответ. |
| referencedUri | java.lang.String | URI, представляющий оригинальное сообщение. |

### replyAll(MailMessage message, ExchangeMessageInfo referencedMessage) {#replyAll-com.aspose.email.MailMessage-com.aspose.email.ExchangeMessageInfo-}
```
public abstract void replyAll(MailMessage message, ExchangeMessageInfo referencedMessage)
```


Ответить отправителю и всем получателям сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Объект [MailMessage](../../com.aspose.email/mailmessage), представляющий заранее составленное сообщение‑ответ. |
| referencedMessage | [ExchangeMessageInfo](../../com.aspose.email/exchangemessageinfo) | The [ExchangeMessageInfo](../../com.aspose.email/exchangemessageinfo) представляющий оригинальное сообщение. |

### resetImpersonation() {#resetImpersonation--}
```
public abstract void resetImpersonation()
```


Выполняет сброс имперсонации.

### resetSubscription() {#resetSubscription--}
```
public abstract void resetSubscription()
```


Сбросить все подписки

### resolveContact(String unresolvedEntry) {#resolveContact-java.lang.String-}
```
public abstract MapiContactCollection resolveContact(String unresolvedEntry)
```


Разрешает неоднозначные имена почтовых ящиков.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| unresolvedEntry | java.lang.String | Имя контакта для разрешения. |

**Returns:**
[MapiContactCollection](../../com.aspose.email/mapicontactcollection) - A [MapiContactCollection](../../com.aspose.email/mapicontactcollection) that represents contacts information.
### resolveContacts(String unresolvedEntry) {#resolveContacts-java.lang.String-}
```
public abstract Contact[] resolveContacts(String unresolvedEntry)
```


Разрешает неоднозначные отображаемые имена почтовых ящиков. Примечание: максимальное количество возвращаемых контактов — 100. Это ограничение используемой команды Exchange.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| unresolvedEntry | java.lang.String | Имя контакта для разрешения. |

**Returns:**
com.aspose.email.Contact[] — массив объектов [Contact](../../com.aspose.email/contact).
### resolveContacts(String unresolvedEntry, int options) {#resolveContacts-java.lang.String-int-}
```
public abstract Contact[] resolveContacts(String unresolvedEntry, int options)
```


Разрешает неоднозначные электронные адреса и отображаемые имена. Примечание: максимальное количество возвращаемых контактов — 100. Это ограничение используемой операции EWS.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| unresolvedEntry | java.lang.String | Имя контакта для разрешения |
| options | int | Перечисляет параметры списка контактов |

**Returns:**
com.aspose.email.Contact[] — контакты, представляющие информацию о контактах
### restore(PersonalStorage pst, RestoreSettings settings) {#restore-com.aspose.email.PersonalStorage-com.aspose.email.RestoreSettings-}
```
public abstract void restore(PersonalStorage pst, RestoreSettings settings)
```


Восстанавливает указанные папки Exchange из заданного личного хранилища.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| pst | [PersonalStorage](../../com.aspose.email/personalstorage) | Личное хранилище, содержащее резервные копии папок Exchange. |
| settings | [RestoreSettings](../../com.aspose.email/restoresettings) | Настройки восстановления. |

### saveMessage(String messageUri, OutputStream stream) {#saveMessage-java.lang.String-java.io.OutputStream-}
```
public abstract void saveMessage(String messageUri, OutputStream stream)
```


Сохраняет сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | java.lang.String | URI сообщения. |
| stream | java.io.OutputStream | Поток. |

### saveMessage(String messageUri, String path) {#saveMessage-java.lang.String-java.lang.String-}
```
public abstract void saveMessage(String messageUri, String path)
```


Сохраняет сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | java.lang.String | URI сообщения. |
| путь | java.lang.String | Путь для сохранения сообщения. |

### saveMessageInternal(String messageUri, System.IO.Stream stream) {#saveMessageInternal-java.lang.String-com.aspose.ms.System.IO.Stream-}
```
public abstract void saveMessageInternal(String messageUri, System.IO.Stream stream)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | java.lang.String |  |
| stream | com.aspose.ms.System.IO.Stream |  |

### send(MailMessage message) {#send-com.aspose.email.MailMessage-}
```
public abstract void send(MailMessage message)
```


Отправляет указанное сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение. |

### send(MailMessage message, FollowUpOptions messageOptions) {#send-com.aspose.email.MailMessage-com.aspose.email.FollowUpOptions-}
```
public abstract void send(MailMessage message, FollowUpOptions messageOptions)
```


Отправляет сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Объект [MailMessage](../../com.aspose.email/mailmessage), который будет отправлен. |
| messageOptions | [FollowUpOptions](../../com.aspose.email/followupoptions) | Объект [FollowUpOptions](../../com.aspose.email/followupoptions), представляющий дополнительные параметры для использования флагов последующего действия и кнопок голосования. |

### send(String from, String to, String subject, String body) {#send-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public abstract void send(String from, String to, String subject, String body)
```


Отправляет указанное сообщение

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| from | java.lang.String | Адрес отправителя |
| к | java.lang.String | Адрес получателя |
| тема | java.lang.String | Тема сообщения |
| тело | java.lang.String | Текст сообщения |

### setCalendarFolderEventFilter(int value) {#setCalendarFolderEventFilter-int-}
```
public abstract void setCalendarFolderEventFilter(int value)
```


Указывает типы событий для папки календаря

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setContactsFolderEventFilter(int value) {#setContactsFolderEventFilter-int-}
```
public abstract void setContactsFolderEventFilter(int value)
```


Указывает типы событий для папки Контакты

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setConversationReadState(String conversationId, boolean isRead) {#setConversationReadState-java.lang.String-boolean-}
```
public abstract void setConversationReadState(String conversationId, boolean isRead)
```


Устанавливает состояние прочтения элементов беседы в указанное значение

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| conversationId | java.lang.String | Идентификатор беседы, который нужно изменить |
| isRead | boolean | Флаг, позволяющий устанавливать состояние прочтения элементов в беседе. |

### setConversationReadState(String conversationId, String contextFolderId, boolean isRead) {#setConversationReadState-java.lang.String-java.lang.String-boolean-}
```
public abstract void setConversationReadState(String conversationId, String contextFolderId, boolean isRead)
```


Устанавливает состояние прочтения элементов беседы, находящихся в указанной папке, в указанное значение

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| conversationId | java.lang.String | Идентификатор беседы, который нужно изменить |
| contextFolderId | java.lang.String | Идентификатор папки, в которой находятся элементы беседы. Примечание: если он установлен в null (или пустой), все элементы беседы будут скопированы |
| isRead | boolean | Флаг, позволяющий устанавливать состояние прочтения элементов в беседе. |

### setCurrentCalendarFolderUri(String value) {#setCurrentCalendarFolderUri-java.lang.String-}
```
public abstract void setCurrentCalendarFolderUri(String value)
```


Получает или задаёт URI текущей папки календаря

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setDeletedItemsFolderEventFilter(int value) {#setDeletedItemsFolderEventFilter-int-}
```
public abstract void setDeletedItemsFolderEventFilter(int value)
```


Указывает типы событий для папки Удалённые элементы

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setDraftsFolderEventFilter(int value) {#setDraftsFolderEventFilter-int-}
```
public abstract void setDraftsFolderEventFilter(int value)
```


Указывает типы событий для папки Черновики

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setEnableDecompression(boolean value) {#setEnableDecompression-boolean-}
```
public abstract void setEnableDecompression(boolean value)
```


Получает или задаёт значение, указывающее, включено ли распаковывание

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setInboxFolderEventFilter(int value) {#setInboxFolderEventFilter-int-}
```
public abstract void setInboxFolderEventFilter(int value)
```


Указывает типы событий для папки Входящие

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setJournalFolderEventFilter(int value) {#setJournalFolderEventFilter-int-}
```
public abstract void setJournalFolderEventFilter(int value)
```


Указывает типы событий для папки Журнал

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setLogFileName(String value) {#setLogFileName-java.lang.String-}
```
public abstract void setLogFileName(String value)
```


Получает или задает имя файла журнала.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setMailboxUri(String value) {#setMailboxUri-java.lang.String-}
```
public abstract void setMailboxUri(String value)
```


Получает или задаёт URI почтового ящика.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setNotesFolderEventFilter(int value) {#setNotesFolderEventFilter-int-}
```
public abstract void setNotesFolderEventFilter(int value)
```


Указывает типы событий для папки Заметки

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setNotificationTimeout(int value) {#setNotificationTimeout-int-}
```
public abstract void setNotificationTimeout(int value)
```


Определяет тайм‑аут для уведомлений сервера

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setNotificationsCheckInterval(int value) {#setNotificationsCheckInterval-int-}
```
public abstract void setNotificationsCheckInterval(int value)
```


Определяет интервал проверки уведомлений

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setOutboxFolderEventFilter(int value) {#setOutboxFolderEventFilter-int-}
```
public abstract void setOutboxFolderEventFilter(int value)
```


Указывает типы событий для папки Исходящие

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setReadFlag(String messageUri) {#setReadFlag-java.lang.String-}
```
public abstract void setReadFlag(String messageUri)
```


Устанавливает флаг прочтения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | java.lang.String | URI сообщения. |

### setReadFlag(String messageUri, boolean isRead) {#setReadFlag-java.lang.String-boolean-}
```
public abstract void setReadFlag(String messageUri, boolean isRead)
```


Помечает указанное сообщение как прочитанное.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | java.lang.String | URI сообщения. |
| isRead | boolean | Значение, указывающее, было ли сообщение прочитано |

### setReconnectCount(int value) {#setReconnectCount-int-}
```
public abstract void setReconnectCount(int value)
```


Получает или задает количество попыток повторного подключения при разрывах соединения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setReturnClientRequestId(boolean value) {#setReturnClientRequestId-boolean-}
```
public abstract void setReturnClientRequestId(boolean value)
```


Получает или задает флаг, указывающий, требуется ли клиенту, чтобы сервер возвращал идентификатор запроса.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setRootFolderEventFilter(int value) {#setRootFolderEventFilter-int-}
```
public abstract void setRootFolderEventFilter(int value)
```


Указывает типы событий для корневой папки

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setSentItemsFolderEventFilter(int value) {#setSentItemsFolderEventFilter-int-}
```
public abstract void setSentItemsFolderEventFilter(int value)
```


Указывает типы событий для папки Отправленные

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setTasksFolderEventFilter(int value) {#setTasksFolderEventFilter-int-}
```
public abstract void setTasksFolderEventFilter(int value)
```


Указывает типы событий для папки Задачи

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setTimezoneId(String value) {#setTimezoneId-java.lang.String-}
```
public abstract void setTimezoneId(String value)
```


Получает или задает идентификатор часового пояса

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setUseDateInLogFileName(boolean value) {#setUseDateInLogFileName-boolean-}
```
public abstract void setUseDateInLogFileName(boolean value)
```


Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setUseSlashAsFolderSeparator(boolean value) {#setUseSlashAsFolderSeparator-boolean-}
```
public abstract void setUseSlashAsFolderSeparator(boolean value)
```


Получает или задает значение, определяющее, используется ли символ '/' в качестве разделителя папок.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### syncFolder(SyncState syncState) {#syncFolder-com.aspose.email.SyncState-}
```
public abstract SyncFolderResult syncFolder(SyncState syncState)
```


Получает изменения элементов в указанной папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| syncState | [SyncState](../../com.aspose.email/syncstate) | Состояние синхронизации. |

**Returns:**
[SyncFolderResult](../../com.aspose.email/syncfolderresult) - Returns result of SyncFolder operation.
### syncFolder(String folderUri) {#syncFolder-java.lang.String-}
```
public abstract SyncFolderResult syncFolder(String folderUri)
```


Получает изменения элементов и подпапок в указанной папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | URI папки |

**Returns:**
[SyncFolderResult](../../com.aspose.email/syncfolderresult) - Returns result of SyncFolder operation.
### syncFolder(String folderUri, int syncType) {#syncFolder-java.lang.String-int-}
```
public abstract SyncFolderResult syncFolder(String folderUri, int syncType)
```


Получает изменения элементов и подпапок в указанной папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | URI папки |
| syncType | int | Тип синхронизации папки |

**Returns:**
[SyncFolderResult](../../com.aspose.email/syncfolderresult) - Returns result of SyncFolder operation.
### syncFolder(String folderUri, String syncState) {#syncFolder-java.lang.String-java.lang.String-}
```
public abstract SyncFolderResult syncFolder(String folderUri, String syncState)
```


Получает изменения элементов в указанной папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | URI папки |
| syncState | java.lang.String | Необязательное состояние синхронизации. Должно быть null при первой синхронизации. |

**Returns:**
[SyncFolderResult](../../com.aspose.email/syncfolderresult) - Returns result of SyncFolder operation.
### syncFolder(String folderUri, String syncState, Iterable<String> ignoreList) {#syncFolder-java.lang.String-java.lang.String-java.lang.Iterable-java.lang.String--}
```
public abstract SyncFolderResult syncFolder(String folderUri, String syncState, Iterable<String> ignoreList)
```


Получает изменения элементов в указанной папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | URI папки |
| syncState | java.lang.String | Необязательное состояние синхронизации. Должно быть null при первой синхронизации. |
| ignoreList | java.lang.Iterable<java.lang.String> | Необязательный список URI элементов, которые следует игнорировать. |

**Returns:**
[SyncFolderResult](../../com.aspose.email/syncfolderresult) - Returns result of SyncFolder operation.
### updateAppointment(Appointment appointment) {#updateAppointment-com.aspose.email.Appointment-}
```
public abstract void updateAppointment(Appointment appointment)
```


Обновляет встречу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| appointment | [Appointment](../../com.aspose.email/appointment) | Календарное событие. |

### updateAppointment(Appointment appointment, String folderUri) {#updateAppointment-com.aspose.email.Appointment-java.lang.String-}
```
public abstract void updateAppointment(Appointment appointment, String folderUri)
```


Обновляет встречу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| appointment | [Appointment](../../com.aspose.email/appointment) | Календарное событие. |
| folderUri | java.lang.String | URI родительской папки встреч. |

### updateAppointment(MapiCalendar appointment) {#updateAppointment-com.aspose.email.MapiCalendar-}
```
public abstract void updateAppointment(MapiCalendar appointment)
```


Обновляет встречу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| appointment | [MapiCalendar](../../com.aspose.email/mapicalendar) | Календарное событие. |

### updateAppointment(MapiCalendar appointment, String folderUri) {#updateAppointment-com.aspose.email.MapiCalendar-java.lang.String-}
```
public abstract void updateAppointment(MapiCalendar appointment, String folderUri)
```


Обновляет встречу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| appointment | [MapiCalendar](../../com.aspose.email/mapicalendar) | Календарное событие. |
| folderUri | java.lang.String | URI родительской папки встреч. |

### updateContact(Contact contact) {#updateContact-com.aspose.email.Contact-}
```
public abstract void updateContact(Contact contact)
```


Обновляет элемент контакта в хранилище Exchange.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contact | [Contact](../../com.aspose.email/contact) | Элемент контакта |

### updateContact(MapiContact contact) {#updateContact-com.aspose.email.MapiContact-}
```
public abstract void updateContact(MapiContact contact)
```


Обновляет элемент контакта в хранилище Exchange.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contact | [MapiContact](../../com.aspose.email/mapicontact) | Элемент контакта |

### updateDelegate(ExchangeDelegateUser delegateUser, String mailbox) {#updateDelegate-com.aspose.email.ExchangeDelegateUser-java.lang.String-}
```
public abstract void updateDelegate(ExchangeDelegateUser delegateUser, String mailbox)
```


Обновляет настройки делегата, которому предоставлен доступ к указанному почтовому ящику.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| delegateUser | [ExchangeDelegateUser](../../com.aspose.email/exchangedelegateuser) | Новые настройки делегирующего пользователя. |
| почтовый ящик | java.lang.String | Почтовый ящик, к которому делегирующий пользователь имеет доступ. |

### updateDelegates(ExchangeDelegateUserCollection delegateUsers, String mailbox) {#updateDelegates-com.aspose.email.ExchangeDelegateUserCollection-java.lang.String-}
```
public abstract void updateDelegates(ExchangeDelegateUserCollection delegateUsers, String mailbox)
```


Обновляет настройки делегатов, которым предоставлен доступ к указанному почтовому ящику.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| delegateUsers | [ExchangeDelegateUserCollection](../../com.aspose.email/exchangedelegateusercollection) | Коллекция [ExchangeDelegateUserCollection](../../com.aspose.email/exchangedelegateusercollection), содержащая новые настройки делегатов. |
| почтовый ящик | java.lang.String | Почтовый ящик, к которому делегирующие пользователи имеют доступ. |

### updateInboxRule(InboxRule rule) {#updateInboxRule-com.aspose.email.InboxRule-}
```
public abstract void updateInboxRule(InboxRule rule)
```


Обновляет указанное правило входящих

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| rule | [InboxRule](../../com.aspose.email/inboxrule) | Правило входящих, которое нужно обновить |

### updateInboxRule(InboxRule rule, String mailbox) {#updateInboxRule-com.aspose.email.InboxRule-java.lang.String-}
```
public abstract void updateInboxRule(InboxRule rule, String mailbox)
```


Обновляет указанное правило входящих

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| rule | [InboxRule](../../com.aspose.email/inboxrule) | Правило входящих, которое нужно обновить |
| почтовый ящик | java.lang.String | Почтовый ящик, в котором находится правило. Примечание: если он установлен в  null  или  empty , правило будет искаться в почтовом ящике по умолчанию |

### updateItems(ExchangeStreamedItem[] items, String parentFolderUri) {#updateItems-com.aspose.email.ExchangeStreamedItem---java.lang.String-}
```
public abstract ExchangeUploadItemResult[] updateItems(ExchangeStreamedItem[] items, String parentFolderUri)
```


Обновляет указанные элементы в почтовом ящике

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| items | [ExchangeStreamedItem\[\]](../../com.aspose.email/exchangestreameditem) | Элементы, которые нужно обновить |
| parentFolderUri | java.lang.String | Указывает папку, содержащую элементы для обновления |

**Returns:**
com.aspose.email.ExchangeUploadItemResult[] - Массив [ExchangeUploadItemResult](../../com.aspose.email/exchangeuploaditemresult).
### updateNote(MapiNote note) {#updateNote-com.aspose.email.MapiNote-}
```
public abstract String updateNote(MapiNote note)
```


Обновляет указанную заметку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| note | [MapiNote](../../com.aspose.email/mapinote) | Объект [MapiNote](../../com.aspose.email/mapinote), содержащий информацию о заметке. |

**Returns:**
java.lang.String — URI заметки.
### updateNote(String uri, MapiNote note) {#updateNote-java.lang.String-com.aspose.email.MapiNote-}
```
public abstract String updateNote(String uri, MapiNote note)
```


Обновляет указанную заметку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uri | java.lang.String | Идентификатор заметки |
| note | [MapiNote](../../com.aspose.email/mapinote) | Объект [MapiNote](../../com.aspose.email/mapinote), содержащий информацию о заметке. |

**Returns:**
java.lang.String — URI заметки.
### updateNote(String uri, MapiNote note, Iterable<PropertyDescriptor> additionalProperties) {#updateNote-java.lang.String-com.aspose.email.MapiNote-java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract String updateNote(String uri, MapiNote note, Iterable<PropertyDescriptor> additionalProperties)
```


Обновляет указанную заметку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uri | java.lang.String | Идентификатор заметки |
| note | [MapiNote](../../com.aspose.email/mapinote) | Объект [MapiNote](../../com.aspose.email/mapinote), содержащий информацию о заметке. |
| additionalProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | Дополнительные свойства MAPI, которые могут использоваться в объекте MAPI. |

**Returns:**
java.lang.String — URI заметки.
### updateSubscription() {#updateSubscription--}
```
public abstract void updateSubscription()
```


Обновляет подписки

### updateTask(ExchangeTask task) {#updateTask-com.aspose.email.ExchangeTask-}
```
public abstract void updateTask(ExchangeTask task)
```


Обновляет указанную задачу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| task | [ExchangeTask](../../com.aspose.email/exchangetask) | Объект [ExchangeTask](../../com.aspose.email/exchangetask), содержащий информацию о задаче. |

### updateTask(ExchangeTask task, int options) {#updateTask-com.aspose.email.ExchangeTask-int-}
```
public abstract void updateTask(ExchangeTask task, int options)
```


Обновляет указанную задачу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| task | [ExchangeTask](../../com.aspose.email/exchangetask) | Объект [ExchangeTask](../../com.aspose.email/exchangetask), содержащий информацию о задаче. |
| options | int | Опции обновления. |

### updateTask(MapiTask task) {#updateTask-com.aspose.email.MapiTask-}
```
public abstract String updateTask(MapiTask task)
```


Обновляет указанную задачу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| task | [MapiTask](../../com.aspose.email/mapitask) | Объект [MapiTask](../../com.aspose.email/mapitask), содержащий информацию о задаче. |

**Returns:**
java.lang.String — URI задачи.
### updateTask(String uri, MapiTask task) {#updateTask-java.lang.String-com.aspose.email.MapiTask-}
```
public abstract String updateTask(String uri, MapiTask task)
```


Обновляет указанную задачу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uri | java.lang.String | Идентификатор задачи |
| task | [MapiTask](../../com.aspose.email/mapitask) | Объект [ExchangeTask](../../com.aspose.email/exchangetask), содержащий информацию о задаче. |

**Returns:**
java.lang.String — URI задачи.
### updateTask(String uri, MapiTask task, Iterable<PropertyDescriptor> additionalProperties) {#updateTask-java.lang.String-com.aspose.email.MapiTask-java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract String updateTask(String uri, MapiTask task, Iterable<PropertyDescriptor> additionalProperties)
```


Обновляет указанную задачу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uri | java.lang.String | Идентификатор задачи |
| task | [MapiTask](../../com.aspose.email/mapitask) | Объект [ExchangeTask](../../com.aspose.email/exchangetask), содержащий информацию о задаче. |
| additionalProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | Дополнительные свойства MAPI, которые могут использоваться в объекте MAPI. |

**Returns:**
java.lang.String — URI задачи.
### updateUserConfiguration(UserConfiguration userConfiguration) {#updateUserConfiguration-com.aspose.email.UserConfiguration-}
```
public abstract void updateUserConfiguration(UserConfiguration userConfiguration)
```


Обновляет указанную конфигурацию пользователя

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| userConfiguration | [UserConfiguration](../../com.aspose.email/userconfiguration) | [UserConfiguration](../../com.aspose.email/userconfiguration) для обновления |

