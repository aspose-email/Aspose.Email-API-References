---
title: "IGraphClient"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет интерфейс клиента Exchange REST."
type: docs
weight: 781
url: /ru/java/com.aspose.email/igraphclient/
---

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable
```
public interface IGraphClient extends System.IDisposable
```

Представляет интерфейс клиента Exchange REST.
## Методы

| Метод | Описание |
| --- | --- |
| [copyFolder(String newParentId, String itemId)](#copyFolder-java.lang.String-java.lang.String-) | Скопировать почтовую папку и её содержимое в другую почтовую папку. |
| [copyMessage(String newParentId, String itemId)](#copyMessage-java.lang.String-java.lang.String-) | Скопировать сообщение в другую почтовую папку. |
| [copyNotebook(String itemId, String groupId, String renameAs)](#copyNotebook-java.lang.String-java.lang.String-java.lang.String-) | Копирует блокнот в папку Notebooks в целевой библиотеке Documents. |
| [createAttachment(String parentId, MapiAttachment attachment)](#createAttachment-java.lang.String-com.aspose.email.MapiAttachment-) | Создаёт новое вложение для указанного элемента |
| [createCalendar(String name)](#createCalendar-java.lang.String-) | Создаёт новый календарь. |
| [createCalendarItem(String calId, MapiCalendar mapiCalendar)](#createCalendarItem-java.lang.String-com.aspose.email.MapiCalendar-) | Создаёт MapiCalendar в указанном календаре |
| [createCategory(String displayName, int preset)](#createCategory-java.lang.String-int-) | Создаёт объект [OutlookCategory](../../com.aspose.email/outlookcategory) в основной списке категорий пользователя. |
| [createContact(String folderId, MapiContact contact)](#createContact-java.lang.String-com.aspose.email.MapiContact-) | Создаёт контакт в указанной папке |
| [createFolder(String folderName)](#createFolder-java.lang.String-) | Создать новую папку. |
| [createFolder(String parentFolderId, String folderName)](#createFolder-java.lang.String-java.lang.String-) | Создать новую папку. |
| [createMessage(String folderId, MailMessage message)](#createMessage-java.lang.String-com.aspose.email.MailMessage-) | Создаёт сообщение в указанной папке |
| [createMessage(String folderId, MapiMessage message)](#createMessage-java.lang.String-com.aspose.email.MapiMessage-) | Создаёт сообщение в указанной папке |
| [createNotebook(GraphNotebook notebook)](#createNotebook-com.aspose.email.GraphNotebook-) | Создать новый блокнот OneNote. |
| [createOrUpdateOverride(ClassificationOverride classificationOverride)](#createOrUpdateOverride-com.aspose.email.ClassificationOverride-) | Создать переопределение для отправителя, идентифицированного по SMTP-адресу. |
| [createOrUpdateOverride(MailAddress sender, int classifyAs)](#createOrUpdateOverride-com.aspose.email.MailAddress-int-) | Создать переопределение для отправителя, идентифицированного по SMTP-адресу. |
| [createRule(InboxRule rule)](#createRule-com.aspose.email.InboxRule-) | Создать правило сообщения, указав набор условий и действий. |
| [createTask(MapiTask task, String taskListUri)](#createTask-com.aspose.email.MapiTask-java.lang.String-) | Создаёт задачу в указанной папке |
| [createTaskList(GraphTaskListInfo taskList)](#createTaskList-com.aspose.email.GraphTaskListInfo-) | Создаёт новый список задач. |
| [delete(String id)](#delete-java.lang.String-) | Удалить объект. |
| [deleteAttachment(String id)](#deleteAttachment-java.lang.String-) | Удаляет вложение |
| [deleteTaskList(String id)](#deleteTaskList-java.lang.String-) | Удалить список задач. |
| [fetchAttachment(String id)](#fetchAttachment-java.lang.String-) | Получает вложение по указанному идентификатору |
| [fetchCalendarItem(String id)](#fetchCalendarItem-java.lang.String-) | Получает MapiCalendar по указанному идентификатору |
| [fetchCategory(String itemId)](#fetchCategory-java.lang.String-) | Получить свойства и связи указанного объекта outlookCategory. |
| [fetchContact(String id)](#fetchContact-java.lang.String-) | Получает MapiContact по указанному идентификатору |
| [fetchMessage(String id)](#fetchMessage-java.lang.String-) | Получает сообщение по указанному идентификатору |
| [fetchNotebook(String itemId)](#fetchNotebook-java.lang.String-) | Получить свойства и связи объекта блокнота. |
| [fetchRule(String itemId)](#fetchRule-java.lang.String-) | Получить свойства и связи объекта правила сообщения. |
| [fetchTask(String id)](#fetchTask-java.lang.String-) | Получает MapiTask по указанному идентификатору |
| [getEndpoint()](#getEndpoint--) | Получает или задает URL конечной точки. |
| [getFolder(String id)](#getFolder-java.lang.String-) | Получает папку по идентификатору. |
| [getMultipleServicesTokenProvider()](#getMultipleServicesTokenProvider--) | Получает или задаёт объект, позволяющий получить токен доступа OAuth. |
| [getOneNoteOperationStatus(String operationId)](#getOneNoteOperationStatus-java.lang.String-) | Получить статус длительной операции OneNote. |
| [getResource()](#getResource--) | Получает или задаёт тип ресурса. |
| [getResourceId()](#getResourceId--) | Получает или задаёт идентификатор ресурса. |
| [getTaskList(String id)](#getTaskList-java.lang.String-) | Получает TaskList по идентификатору. |
| [getTenantId()](#getTenantId--) | Получает или задает идентификатор арендатора |
| [getTimeout()](#getTimeout--) | Получает или задает количество миллисекунд ожидания до истечения времени операции. |
| [getTokenProvider()](#getTokenProvider--) | Получает или задаёт объект, позволяющий получить токен доступа OAuth. |
| [listAttachments(String id)](#listAttachments-java.lang.String-) | Список вложений из родительского сообщения. |
| [listCalendarItems(String id)](#listCalendarItems-java.lang.String-) | Список MapiCalendar из календаря. |
| [listCalendars()](#listCalendars--) | Список элементов CalendarInfo. |
| [listCategories()](#listCategories--) | Получить все категории, определённые для пользователя. |
| [listCategoriesInternal()](#listCategoriesInternal--) |  |
| [listContactFolders()](#listContactFolders--) | Получить коллекцию дочерних папок в корневой папке контактов. |
| [listContacts(String id)](#listContacts-java.lang.String-) | Список MapiContact из родительской папки. |
| [listFolders()](#listFolders--) | Список папок из корневой папки. |
| [listFolders(String id)](#listFolders-java.lang.String-) | Список папок из родительской папки для папок, отображаемых в обычных почтовых клиентах, например входящие. |
| [listMessages(String id)](#listMessages-java.lang.String-) | Список GraphMessageInfo из родительской папки. |
| [listMessages(String id, PageInfo page, MailQuery query)](#listMessages-java.lang.String-com.aspose.email.PageInfo-com.aspose.email.MailQuery-) | Список GraphMessageInfo из родительской папки. |
| [listNotebooks()](#listNotebooks--) | Получить список объектов блокнота. |
| [listOverrides()](#listOverrides--) | Получить переопределения, которые пользователь настроил для постоянной классификации сообщений от определённых отправителей определённым образом. |
| [listOverridesInternal()](#listOverridesInternal--) |  |
| [listRules()](#listRules--) | Получить все объекты messageRule, определённые для входящих пользователя. |
| [listRulesInternal()](#listRulesInternal--) |  |
| [listTaskLists()](#listTaskLists--) | Список элементов TaskList. |
| [listTasks(String id)](#listTasks-java.lang.String-) | Список MapiTask из родительского TaskList. |
| [moveFolder(String newParentId, String itemId)](#moveFolder-java.lang.String-java.lang.String-) | Переместить почтовую папку и её содержимое в другую почтовую папку. |
| [moveMessage(String newParentId, String itemId)](#moveMessage-java.lang.String-java.lang.String-) | Переместить сообщение в другую почтовую папку. |
| [send(MailMessage message)](#send-com.aspose.email.MailMessage-) | Отправляет электронное сообщение в формате MIME |
| [send(MapiMessage message)](#send-com.aspose.email.MapiMessage-) | Отправляет электронное сообщение |
| [send(MapiMessage message, boolean saveToSentItems)](#send-com.aspose.email.MapiMessage-boolean-) | Отправляет электронное сообщение |
| [send(String itemId)](#send-java.lang.String-) | Отправить сообщение из папки черновиков. |
| [sendAsMime(MapiMessage message)](#sendAsMime-com.aspose.email.MapiMessage-) | Отправляет электронное сообщение в формате MIME |
| [setEndpoint(String value)](#setEndpoint-java.lang.String-) | Получает или задает URL конечной точки. |
| [setMultipleServicesTokenProvider(IMultipleServicesTokenProvider value)](#setMultipleServicesTokenProvider-com.aspose.email.IMultipleServicesTokenProvider-) | Получает или задаёт объект, позволяющий получить токен доступа OAuth. |
| [setRead(String itemId)](#setRead-java.lang.String-) | Пометить сообщение как прочитанное. |
| [setResource(int value)](#setResource-int-) | Получает или задаёт тип ресурса. |
| [setResourceId(String value)](#setResourceId-java.lang.String-) | Получает или задаёт идентификатор ресурса. |
| [setTenantId(String value)](#setTenantId-java.lang.String-) | Получает или задает идентификатор арендатора |
| [setTimeout(int value)](#setTimeout-int-) | Получает или задает количество миллисекунд ожидания до истечения времени операции. |
| [setTokenProvider(ITokenProvider value)](#setTokenProvider-com.aspose.email.ITokenProvider-) | Получает или задаёт объект, позволяющий получить токен доступа OAuth. |
| [updateCalendarItem(MapiCalendar mapiCalendar)](#updateCalendarItem-com.aspose.email.MapiCalendar-) | Обновления MapiCalendar |
| [updateCalendarItem(MapiCalendar mapiCalendar, UpdateSettings updateSettings)](#updateCalendarItem-com.aspose.email.MapiCalendar-com.aspose.email.UpdateSettings-) | Обновления встречи |
| [updateCategory(OutlookCategory category)](#updateCategory-com.aspose.email.OutlookCategory-) | Обновляет предустановленную константу цвета для указанной категории |
| [updateContact(MapiContact contact)](#updateContact-com.aspose.email.MapiContact-) | Обновления контакта |
| [updateFolder(GraphFolderInfo folderInfo)](#updateFolder-com.aspose.email.GraphFolderInfo-) | Обновления папки. |
| [updateMessage(MailMessage message)](#updateMessage-com.aspose.email.MailMessage-) | Обновления сообщения |
| [updateMessage(MailMessage message, UpdateSettings updateSettings)](#updateMessage-com.aspose.email.MailMessage-com.aspose.email.UpdateSettings-) | Обновления сообщения |
| [updateMessage(MapiMessage message)](#updateMessage-com.aspose.email.MapiMessage-) | Обновления сообщения |
| [updateMessage(MapiMessage message, UpdateSettings updateSettings)](#updateMessage-com.aspose.email.MapiMessage-com.aspose.email.UpdateSettings-) | Обновления сообщения |
| [updateOverride(ClassificationOverride classificationOverride)](#updateOverride-com.aspose.email.ClassificationOverride-) | Измените поле classifyAs переопределения согласно указаниям. |
| [updateRule(InboxRule rule)](#updateRule-com.aspose.email.InboxRule-) | Измените записываемые свойства объекта messageRule и сохраните изменения. |
| [updateTask(MapiTask task)](#updateTask-com.aspose.email.MapiTask-) | Обновления Task |
| [updateTask(MapiTask task, UpdateSettings updateSettings)](#updateTask-com.aspose.email.MapiTask-com.aspose.email.UpdateSettings-) | Обновления Task |
| [updateTaskList(GraphTaskListInfo taskList)](#updateTaskList-com.aspose.email.GraphTaskListInfo-) | Обновления TaskList. |
### copyFolder(String newParentId, String itemId) {#copyFolder-java.lang.String-java.lang.String-}
```
public abstract GraphFolderInfo copyFolder(String newParentId, String itemId)
```


Скопировать почтовую папку и её содержимое в другую почтовую папку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| newParentId | java.lang.String | Идентификатор новой родительской папки |
| itemId | java.lang.String | Идентификатор элемента для копирования |

**Returns:**
[GraphFolderInfo](../../com.aspose.email/graphfolderinfo) - Copied folder
### copyMessage(String newParentId, String itemId) {#copyMessage-java.lang.String-java.lang.String-}
```
public abstract MapiMessage copyMessage(String newParentId, String itemId)
```


Скопировать сообщение в другую почтовую папку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| newParentId | java.lang.String | Идентификатор новой родительской папки |
| itemId | java.lang.String | Идентификатор элемента для копирования |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - Copied message
### copyNotebook(String itemId, String groupId, String renameAs) {#copyNotebook-java.lang.String-java.lang.String-java.lang.String-}
```
public abstract String copyNotebook(String itemId, String groupId, String renameAs)
```


Копирует блокнот в папку Notebooks в целевой библиотеке Documents. Папка создаётся, если её нет. Для операций Copy следует асинхронный шаблон вызова: сначала вызывайте действие Copy, затем опрашивайте конечную точку операции для получения результата. Разрешения. Для вызова этого API требуется одно из следующих разрешений. Делегированные (рабочая или учебная учётная запись) Notes.Create, Notes.ReadWrite, Notes.ReadWrite.All Делегированные (личная учётная запись Microsoft) Notes.Create, Notes.ReadWrite Приложение Notes.ReadWrite.All

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| itemId | java.lang.String | Идентификатор элемента для копирования |
| groupId | java.lang.String | Идентификатор группы, в которую производится копирование. Используйте только при копировании в группу Office 365. |
| renameAs | java.lang.String | Имя копии. По умолчанию используется имя существующего элемента. |

**Returns:**
java.lang.String — если успешно, этот метод возвращает строку Operation-Location. Вы можете использовать это значение для получения статуса операции.
### createAttachment(String parentId, MapiAttachment attachment) {#createAttachment-java.lang.String-com.aspose.email.MapiAttachment-}
```
public abstract MapiAttachment createAttachment(String parentId, MapiAttachment attachment)
```


Создаёт новое вложение для указанного элемента

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| parentId | java.lang.String | Идентификатор элемента |
| attachment | [MapiAttachment](../../com.aspose.email/mapiattachment) | Вложение для создания |

**Returns:**
[MapiAttachment](../../com.aspose.email/mapiattachment) - Returns created attachment
### createCalendar(String name) {#createCalendar-java.lang.String-}
```
public abstract GraphCalendarInfo createCalendar(String name)
```


Создаёт новый календарь.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Новое имя календаря |

**Returns:**
[GraphCalendarInfo](../../com.aspose.email/graphcalendarinfo) - Returns CalendarInfo [GraphCalendarInfo](../../com.aspose.email/graphcalendarinfo)
### createCalendarItem(String calId, MapiCalendar mapiCalendar) {#createCalendarItem-java.lang.String-com.aspose.email.MapiCalendar-}
```
public abstract MapiCalendar createCalendarItem(String calId, MapiCalendar mapiCalendar)
```


Создаёт MapiCalendar в указанном календаре

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calId | java.lang.String | Идентификатор календаря |
| mapiCalendar | [MapiCalendar](../../com.aspose.email/mapicalendar) | MapiCalendar для создания |

**Returns:**
[MapiCalendar](../../com.aspose.email/mapicalendar) - Created MapiCalendar
### createCategory(String displayName, int preset) {#createCategory-java.lang.String-int-}
```
public abstract OutlookCategory createCategory(String displayName, int preset)
```


Создаёт объект [OutlookCategory](../../com.aspose.email/outlookcategory) в основной списке категорий пользователя.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| displayName | java.lang.String | Уникальное имя, идентифицирующее категорию в почтовом ящике пользователя. |
| предустановка | int | предустановленная константа цвета, характеризующая категорию и сопоставляемая с одним из 25 предопределённых цветов. |

**Returns:**
[OutlookCategory](../../com.aspose.email/outlookcategory) - Category by which a user can group Outlook items such as messages and events
### createContact(String folderId, MapiContact contact) {#createContact-java.lang.String-com.aspose.email.MapiContact-}
```
public abstract MapiContact createContact(String folderId, MapiContact contact)
```


Создаёт контакт в указанной папке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderId | java.lang.String | Идентификатор родительской папки |
| contact | [MapiContact](../../com.aspose.email/mapicontact) | MapiContact для создания |

**Returns:**
[MapiContact](../../com.aspose.email/mapicontact) - Created contact
### createFolder(String folderName) {#createFolder-java.lang.String-}
```
public abstract GraphFolderInfo createFolder(String folderName)
```


Создать новую папку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderName | java.lang.String | Имя папки |

**Returns:**
[GraphFolderInfo](../../com.aspose.email/graphfolderinfo) - Returns created folder
### createFolder(String parentFolderId, String folderName) {#createFolder-java.lang.String-java.lang.String-}
```
public abstract GraphFolderInfo createFolder(String parentFolderId, String folderName)
```


Создать новую папку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderId | java.lang.String | Идентификатор родительской папки |
| folderName | java.lang.String | Имя папки |

**Returns:**
[GraphFolderInfo](../../com.aspose.email/graphfolderinfo) - Returns folder for specified id
### createMessage(String folderId, MailMessage message) {#createMessage-java.lang.String-com.aspose.email.MailMessage-}
```
public abstract MailMessage createMessage(String folderId, MailMessage message)
```


Создаёт сообщение в указанной папке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderId | java.lang.String | Идентификатор родительской папки |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Mime‑сообщение для создания |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - Created message
### createMessage(String folderId, MapiMessage message) {#createMessage-java.lang.String-com.aspose.email.MapiMessage-}
```
public abstract MapiMessage createMessage(String folderId, MapiMessage message)
```


Создаёт сообщение в указанной папке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderId | java.lang.String | Идентификатор родительской папки |
| message | [MapiMessage](../../com.aspose.email/mapimessage) | Mapi‑сообщение для создания |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - Created message
### createNotebook(GraphNotebook notebook) {#createNotebook-com.aspose.email.GraphNotebook-}
```
public abstract GraphNotebook createNotebook(GraphNotebook notebook)
```


Создайте новый блокнот OneNote. Разрешения Один из следующих разрешений требуется для вызова этого API. Делегированные (рабочая или учебная учетная запись) Notes.Create, Notes.ReadWrite, Notes.ReadWrite.All Делегированные (личная учетная запись Microsoft) Notes.Create, Notes.ReadWrite Приложение Notes.ReadWrite.All

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| notebook | [GraphNotebook](../../com.aspose.email/graphnotebook) | Блокнот для создания |

**Returns:**
[GraphNotebook](../../com.aspose.email/graphnotebook) - Created notebook
### createOrUpdateOverride(ClassificationOverride classificationOverride) {#createOrUpdateOverride-com.aspose.email.ClassificationOverride-}
```
public abstract ClassificationOverride createOrUpdateOverride(ClassificationOverride classificationOverride)
```


Создайте переопределение для отправителя, идентифицированного SMTP‑адресом. Будущие сообщения с этого SMTP‑адреса будут постоянно классифицироваться в соответствии с указанным в переопределении. Примечание: - Если переопределение уже существует с тем же SMTP‑адресом, то поля classifyAs и name этого переопределения обновляются предоставленными значениями. - Максимальное количество переопределений, поддерживаемых для почтового ящика, составляет 1000, основываясь на уникальных SMTP‑адресах отправителей. Разрешения: Делегированные (рабочая или учебная учетная запись) Mail.ReadWrite Делегированные (личная учетная запись Microsoft) Mail.ReadWrite Приложение Mail.ReadWrite

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| classificationOverride | [ClassificationOverride](../../com.aspose.email/classificationoverride) |  |

**Returns:**
[ClassificationOverride](../../com.aspose.email/classificationoverride) - 
### createOrUpdateOverride(MailAddress sender, int classifyAs) {#createOrUpdateOverride-com.aspose.email.MailAddress-int-}
```
public abstract ClassificationOverride createOrUpdateOverride(MailAddress sender, int classifyAs)
```


Создайте переопределение для отправителя, идентифицированного SMTP‑адресом. Будущие сообщения с этого SMTP‑адреса будут постоянно классифицироваться в соответствии с указанным в переопределении. Примечание: - Если переопределение уже существует с тем же SMTP‑адресом, то поля classifyAs и name этого переопределения обновляются предоставленными значениями. - Максимальное количество переопределений, поддерживаемых для почтового ящика, составляет 1000, основываясь на уникальных SMTP‑адресах отправителей. Разрешения: Делегированные (рабочая или учебная учетная запись) Mail.ReadWrite Делегированные (личная учетная запись Microsoft) Mail.ReadWrite Приложение Mail.ReadWrite

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sender | [MailAddress](../../com.aspose.email/mailaddress) | Информация об адресе электронной почты отправителя, для которого создано переопределение. |
| classifyAs | int | Значение, указывающее, как входящие сообщения от конкретного отправителя всегда должны классифицироваться. |

**Returns:**
[ClassificationOverride](../../com.aspose.email/classificationoverride) - 
### createRule(InboxRule rule) {#createRule-com.aspose.email.InboxRule-}
```
public abstract InboxRule createRule(InboxRule rule)
```


Создайте правило сообщения, указав набор условий и действий. Outlook выполняет эти действия, если входящее сообщение во Входящих пользователя соответствует указанным условиям. Разрешения Один из следующих разрешений требуется для вызова этого API. Чтобы узнать больше, включая то, как выбрать разрешения, см. Разрешения. Делегированные (рабочая или учебная учетная запись) MailboxSettings.ReadWrite Делегированные (личная учетная запись Microsoft) MailboxSettings.ReadWrite Приложение MailboxSettings.ReadWrite

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| rule | [InboxRule](../../com.aspose.email/inboxrule) | Правило для создания во Входящих |

**Returns:**
[InboxRule](../../com.aspose.email/inboxrule) - Created rule
### createTask(MapiTask task, String taskListUri) {#createTask-com.aspose.email.MapiTask-java.lang.String-}
```
public abstract MapiTask createTask(MapiTask task, String taskListUri)
```


Создаёт задачу в указанной папке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| task | [MapiTask](../../com.aspose.email/mapitask) | MapiTask для создания |
| taskListUri | java.lang.String | URI родительского списка задач |

**Returns:**
[MapiTask](../../com.aspose.email/mapitask) - Created MapiTask
### createTaskList(GraphTaskListInfo taskList) {#createTaskList-com.aspose.email.GraphTaskListInfo-}
```
public abstract GraphTaskListInfo createTaskList(GraphTaskListInfo taskList)
```


Создаёт новый список задач.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| taskList | [GraphTaskListInfo](../../com.aspose.email/graphtasklistinfo) | Новый список задач [GraphTaskListInfo](../../com.aspose.email/graphtasklistinfo) |

**Returns:**
[GraphTaskListInfo](../../com.aspose.email/graphtasklistinfo) - Returns created TaskListInfo
### delete(String id) {#delete-java.lang.String-}
```
public abstract void delete(String id)
```


Удалить объект.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Идентификатор объекта для удаления |

### deleteAttachment(String id) {#deleteAttachment-java.lang.String-}
```
public abstract void deleteAttachment(String id)
```


Удаляет вложение

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Идентификатор вложения для удаления |

### deleteTaskList(String id) {#deleteTaskList-java.lang.String-}
```
public abstract void deleteTaskList(String id)
```


Удалить список задач.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Идентификатор списка задач для удаления |

### fetchAttachment(String id) {#fetchAttachment-java.lang.String-}
```
public abstract MapiAttachment fetchAttachment(String id)
```


Получает вложение по указанному идентификатору

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Идентификатор вложения |

**Returns:**
[MapiAttachment](../../com.aspose.email/mapiattachment) - Returns attachment
### fetchCalendarItem(String id) {#fetchCalendarItem-java.lang.String-}
```
public abstract MapiCalendar fetchCalendarItem(String id)
```


Получает MapiCalendar по указанному идентификатору

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Идентификатор MapiCalendar |

**Returns:**
[MapiCalendar](../../com.aspose.email/mapicalendar) - Returns MapiCalendar
### fetchCategory(String itemId) {#fetchCategory-java.lang.String-}
```
public abstract OutlookCategory fetchCategory(String itemId)
```


Получить свойства и связи указанного объекта outlookCategory.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| itemId | java.lang.String | Идентификатор элемента для получения |

**Returns:**
[OutlookCategory](../../com.aspose.email/outlookcategory) - Category specified by id
### fetchContact(String id) {#fetchContact-java.lang.String-}
```
public abstract MapiContact fetchContact(String id)
```


Получает MapiContact по указанному идентификатору

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Идентификатор контакта |

**Returns:**
[MapiContact](../../com.aspose.email/mapicontact) - Returns MapiContact
### fetchMessage(String id) {#fetchMessage-java.lang.String-}
```
public abstract MapiMessage fetchMessage(String id)
```


Получает сообщение по указанному идентификатору

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Идентификатор сообщения для получения |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - Mapi message
### fetchNotebook(String itemId) {#fetchNotebook-java.lang.String-}
```
public abstract GraphNotebook fetchNotebook(String itemId)
```


Получить свойства и отношения объекта блокнота. Разрешения: для вызова этого API требуется одно из следующих разрешений. Делегированные (учетная запись организации или учебного заведения) Notes.Create, Notes.Read, Notes.ReadWrite, Notes.Read.All, Notes.ReadWrite.All Делегированные (личная учетная запись Microsoft) Notes.Create, Notes.Read, Notes.ReadWrite Приложение Notes.Read.All, Notes.ReadWrite.All

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| itemId | java.lang.String | Идентификатор элемента |

**Returns:**
[GraphNotebook](../../com.aspose.email/graphnotebook) - Notebook object
### fetchRule(String itemId) {#fetchRule-java.lang.String-}
```
public abstract InboxRule fetchRule(String itemId)
```


Получить свойства и отношения объекта правила сообщения. Разрешения: для вызова этого API требуется одно из следующих разрешений. Чтобы узнать больше, включая выбор разрешений, см. Разрешения. Делегированные (учетная запись организации или учебного заведения) MailboxSettings.Read Делегированные (личная учетная запись Microsoft) MailboxSettings.Read Приложение MailboxSettings.Read

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| itemId | java.lang.String | Идентификатор элемента |

**Returns:**
[InboxRule](../../com.aspose.email/inboxrule) - Inbox rule
### fetchTask(String id) {#fetchTask-java.lang.String-}
```
public abstract MapiTask fetchTask(String id)
```


Получает MapiTask по указанному идентификатору

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Идентификатор MapiTask |

**Returns:**
[MapiTask](../../com.aspose.email/mapitask) - Returns MapiTask
### getEndpoint() {#getEndpoint--}
```
public abstract String getEndpoint()
```


Получает или задает URL конечной точки.

**Returns:**
java.lang.String
### getFolder(String id) {#getFolder-java.lang.String-}
```
public abstract GraphFolderInfo getFolder(String id)
```


Получает папку по идентификатору.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Идентификатор папки |

**Returns:**
[GraphFolderInfo](../../com.aspose.email/graphfolderinfo) - Returns folder for specified id
### getMultipleServicesTokenProvider() {#getMultipleServicesTokenProvider--}
```
public abstract IMultipleServicesTokenProvider getMultipleServicesTokenProvider()
```


Получает или задаёт объект, позволяющий получить токен доступа OAuth.

**Returns:**
[IMultipleServicesTokenProvider](../../com.aspose.email/imultipleservicestokenprovider)
### getOneNoteOperationStatus(String operationId) {#getOneNoteOperationStatus-java.lang.String-}
```
public abstract GraphOnenoteOperation getOneNoteOperationStatus(String operationId)
```


Получить статус длительной операции OneNote. Это относится к операциям, которые возвращают заголовок Operation-Location в ответе, таким как CopyNotebook, CopyToNotebook, CopyToSectionGroup и CopyToSection. Вы можете опрашивать конечную точку Operation-Location, пока свойство status не вернёт значение completed или failed. Если статус completed, свойство resourceLocation содержит URI конечной точки ресурса. Если статус failed, свойства error и @api.diagnostics предоставляют информацию об ошибке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| operationId | java.lang.String | Идентификатор операции |

**Returns:**
[GraphOnenoteOperation](../../com.aspose.email/graphonenoteoperation) - 
### getResource() {#getResource--}
```
public abstract int getResource()
```


Получает или задаёт тип ресурса.

**Returns:**
int
### getResourceId() {#getResourceId--}
```
public abstract String getResourceId()
```


Получает или задает идентификатор ресурса. Например, для пользователей это может быть основное имя пользователя (UPN) или идентификатор пользователя.

**Returns:**
java.lang.String
### getTaskList(String id) {#getTaskList-java.lang.String-}
```
public abstract GraphTaskListInfo getTaskList(String id)
```


Получает TaskList по идентификатору.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Идентификатор списка задач |

**Returns:**
[GraphTaskListInfo](../../com.aspose.email/graphtasklistinfo) - Returns TaskListInfo for specified id
### getTenantId() {#getTenantId--}
```
public abstract String getTenantId()
```


Получает или задает идентификатор арендатора

**Returns:**
java.lang.String
### getTimeout() {#getTimeout--}
```
public abstract int getTimeout()
```


Получает или задает количество миллисекунд ожидания до истечения времени операции. Значение по умолчанию — 100 000 миллисекунд (100 секунд).

**Returns:**
int
### getTokenProvider() {#getTokenProvider--}
```
public abstract ITokenProvider getTokenProvider()
```


Получает или задаёт объект, позволяющий получить токен доступа OAuth.

**Returns:**
[ITokenProvider](../../com.aspose.email/itokenprovider)
### listAttachments(String id) {#listAttachments-java.lang.String-}
```
public abstract MapiAttachmentCollection listAttachments(String id)
```


Список вложений из родительского сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Идентификатор родительского сообщения |

**Returns:**
[MapiAttachmentCollection](../../com.aspose.email/mapiattachmentcollection) - Returns list of attachments of a message
### listCalendarItems(String id) {#listCalendarItems-java.lang.String-}
```
public abstract MapiCalendarCollection listCalendarItems(String id)
```


Список MapiCalendar из календаря.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Идентификатор календаря |

**Returns:**
[MapiCalendarCollection](../../com.aspose.email/mapicalendarcollection) - Returns list of MapiCalendar
### listCalendars() {#listCalendars--}
```
public abstract GraphCalendarInfoCollection listCalendars()
```


Список элементов CalendarInfo.

**Returns:**
[GraphCalendarInfoCollection](../../com.aspose.email/graphcalendarinfocollection) - Returns list of CalendarInfo [GraphCalendarInfo](../../com.aspose.email/graphcalendarinfo)
### listCategories() {#listCategories--}
```
public abstract List<OutlookCategory> listCategories()
```


Получить все категории, определённые для пользователя.

**Returns:**
java.util.List<com.aspose.email.OutlookCategory> - Возвращает список категорий для пользователя
### listCategoriesInternal() {#listCategoriesInternal--}
```
public abstract System.Collections.Generic.List<OutlookCategory> listCategoriesInternal()
```




**Returns:**
com.aspose.ms.System.Collections.Generic.List<com.aspose.email.OutlookCategory>
### listContactFolders() {#listContactFolders--}
```
public abstract GraphFolderInfoCollection listContactFolders()
```


Получить коллекцию дочерних папок в корневой папке контактов.

**Returns:**
[GraphFolderInfoCollection](../../com.aspose.email/graphfolderinfocollection) - RReturns list of subfolders of the root contact folder
### listContacts(String id) {#listContacts-java.lang.String-}
```
public abstract MapiContactCollection listContacts(String id)
```


Список MapiContact из родительской папки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Идентификатор родительской папки |

**Returns:**
[MapiContactCollection](../../com.aspose.email/mapicontactcollection) - Returns list of MapiContact of the folder
### listFolders() {#listFolders--}
```
public abstract GraphFolderInfoCollection listFolders()
```


Список папок из корневой папки.

**Returns:**
[GraphFolderInfoCollection](../../com.aspose.email/graphfolderinfocollection) - Returns list of subfolders of the root folder
### listFolders(String id) {#listFolders-java.lang.String-}
```
public abstract GraphFolderInfoCollection listFolders(String id)
```


Список папок из родительской папки для папок, отображаемых в обычных почтовых клиентах, например входящие.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Идентификатор родительской папки |

**Returns:**
[GraphFolderInfoCollection](../../com.aspose.email/graphfolderinfocollection) - Returns list of subfolders of the root folder
### listMessages(String id) {#listMessages-java.lang.String-}
```
public abstract GraphMessageInfoCollection listMessages(String id)
```


Список GraphMessageInfo из родительской папки. [GraphKnownFolders](../../com.aspose.email/graphknownfolders) определяет известные папки, которые можно использовать в качестве идентификатора папки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Идентификатор родительской папки |

**Returns:**
[GraphMessageInfoCollection](../../com.aspose.email/graphmessageinfocollection) - Returns list of GraphMessageInfo of the folder
### listMessages(String id, PageInfo page, MailQuery query) {#listMessages-java.lang.String-com.aspose.email.PageInfo-com.aspose.email.MailQuery-}
```
public abstract GraphMessagePageInfo listMessages(String id, PageInfo page, MailQuery query)
```


Список GraphMessageInfo из родительской папки. [GraphKnownFolders](../../com.aspose.email/graphknownfolders) определяет известные папки, которые можно использовать в качестве идентификатора папки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Идентификатор родительской папки |
| page | [PageInfo](../../com.aspose.email/pageinfo) | Информация о странице |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) которая представляет запрос поиска. |

**Returns:**
[GraphMessagePageInfo](../../com.aspose.email/graphmessagepageinfo) - Returns list of GraphMessageInfo of the folder
### listNotebooks() {#listNotebooks--}
```
public abstract GraphNotebookCollection listNotebooks()
```


Получить список объектов блокнота. Разрешения: для вызова этого API требуется одно из следующих разрешений. Делегированные (учетная запись организации или учебного заведения) Notes.Create, Notes.Read, Notes.ReadWrite, Notes.Read.All, Notes.ReadWrite.All Делегированные (личная учетная запись Microsoft) Notes.Create, Notes.Read, Notes.ReadWrite Приложение Notes.Read.All, Notes.ReadWrite.All

**Returns:**
[GraphNotebookCollection](../../com.aspose.email/graphnotebookcollection) - List of notebooks
### listOverrides() {#listOverrides--}
```
public abstract List<ClassificationOverride> listOverrides()
```


Получить переопределения, которые пользователь настроил для постоянной классификации сообщений от определённых отправителей определённым образом. Каждое переопределение соответствует SMTP‑адресу отправителя. Изначально у пользователя нет переопределений. Разрешения: для вызова этого API требуется одно из следующих разрешений. Чтобы узнать больше, включая выбор разрешений, см. Разрешения. Делегированные (учетная запись организации или учебного заведения) Mail.Read Делегированные (личная учетная запись Microsoft) Mail.Read Приложение Mail.Read

**Returns:**
java.util.List<com.aspose.email.ClassificationOverride> -
### listOverridesInternal() {#listOverridesInternal--}
```
public abstract System.Collections.Generic.List<ClassificationOverride> listOverridesInternal()
```




**Returns:**
com.aspose.ms.System.Collections.Generic.List<com.aspose.email.ClassificationOverride>
### listRules() {#listRules--}
```
public abstract List<InboxRule> listRules()
```


Получить все объекты messageRule, определённые для входящих пользователя. Разрешения: для вызова этого API требуется одно из следующих разрешений. Чтобы узнать больше, включая выбор разрешений, см. Разрешения. Делегированные (учетная запись организации или учебного заведения) MailboxSettings.Read Делегированные (личная учетная запись Microsoft) MailboxSettings.Read Приложение MailboxSettings.Read

**Returns:**
java.util.List<com.aspose.email.InboxRule> - Список правил входящих
### listRulesInternal() {#listRulesInternal--}
```
public abstract System.Collections.Generic.List<InboxRule> listRulesInternal()
```




**Returns:**
com.aspose.ms.System.Collections.Generic.List<com.aspose.email.InboxRule>
### listTaskLists() {#listTaskLists--}
```
public abstract GraphTaskListInfoCollection listTaskLists()
```


Список элементов TaskList.

**Returns:**
[GraphTaskListInfoCollection](../../com.aspose.email/graphtasklistinfocollection) - Returns list of TaskList [GraphTaskListInfo](../../com.aspose.email/graphtasklistinfo)
### listTasks(String id) {#listTasks-java.lang.String-}
```
public abstract MapiTaskCollection listTasks(String id)
```


Список MapiTask из родительского TaskList.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Идентификатор родительского списка задач |

**Returns:**
[MapiTaskCollection](../../com.aspose.email/mapitaskcollection) - Returns list of MapiTask of the TaskList
### moveFolder(String newParentId, String itemId) {#moveFolder-java.lang.String-java.lang.String-}
```
public abstract GraphFolderInfo moveFolder(String newParentId, String itemId)
```


Переместить почтовую папку и её содержимое в другую почтовую папку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| newParentId | java.lang.String | Идентификатор новой родительской папки |
| itemId | java.lang.String | Идентификатор элемента для перемещения |

**Returns:**
[GraphFolderInfo](../../com.aspose.email/graphfolderinfo) - Moved folder
### moveMessage(String newParentId, String itemId) {#moveMessage-java.lang.String-java.lang.String-}
```
public abstract MapiMessage moveMessage(String newParentId, String itemId)
```


Переместить сообщение в другую почтовую папку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| newParentId | java.lang.String | Идентификатор новой родительской папки |
| itemId | java.lang.String | Идентификатор элемента для перемещения |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - Moved folder
### send(MailMessage message) {#send-com.aspose.email.MailMessage-}
```
public abstract void send(MailMessage message)
```


Отправляет электронное сообщение в формате MIME

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Mime‑сообщение для отправки |

### send(MapiMessage message) {#send-com.aspose.email.MapiMessage-}
```
public abstract void send(MapiMessage message)
```


Отправляет электронное сообщение

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MapiMessage](../../com.aspose.email/mapimessage) | Mapi‑сообщение для отправки |

### send(MapiMessage message, boolean saveToSentItems) {#send-com.aspose.email.MapiMessage-boolean-}
```
public abstract void send(MapiMessage message, boolean saveToSentItems)
```


Отправляет электронное сообщение

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MapiMessage](../../com.aspose.email/mapimessage) | Mapi‑сообщение для отправки |
| saveToSentItems | boolean | Указывает, сохранять ли сообщение в папку Sent Items. |

### send(String itemId) {#send-java.lang.String-}
```
public abstract void send(String itemId)
```


Отправить сообщение из папки черновиков. Черновик сообщения может быть новым черновиком, черновиком ответа, черновиком ответа всем или черновиком пересылки. Затем сообщение сохраняется в папку Sent Items.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| itemId | java.lang.String | Идентификатор элемента черновика сообщения |

### sendAsMime(MapiMessage message) {#sendAsMime-com.aspose.email.MapiMessage-}
```
public abstract void sendAsMime(MapiMessage message)
```


Отправляет электронное сообщение в формате MIME

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MapiMessage](../../com.aspose.email/mapimessage) | Mapi‑сообщение для отправки |

### setEndpoint(String value) {#setEndpoint-java.lang.String-}
```
public abstract void setEndpoint(String value)
```


Получает или задает URL конечной точки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setMultipleServicesTokenProvider(IMultipleServicesTokenProvider value) {#setMultipleServicesTokenProvider-com.aspose.email.IMultipleServicesTokenProvider-}
```
public abstract void setMultipleServicesTokenProvider(IMultipleServicesTokenProvider value)
```


Получает или задаёт объект, позволяющий получить токен доступа OAuth.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [IMultipleServicesTokenProvider](../../com.aspose.email/imultipleservicestokenprovider) |  |

### setRead(String itemId) {#setRead-java.lang.String-}
```
public abstract void setRead(String itemId)
```


Пометить сообщение как прочитанное.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| itemId | java.lang.String | Идентификатор элемента для пометки как прочитанного |

### setResource(int value) {#setResource-int-}
```
public abstract void setResource(int value)
```


Получает или задаёт тип ресурса.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setResourceId(String value) {#setResourceId-java.lang.String-}
```
public abstract void setResourceId(String value)
```


Получает или задает идентификатор ресурса. Например, для пользователей это может быть основное имя пользователя (UPN) или идентификатор пользователя.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setTenantId(String value) {#setTenantId-java.lang.String-}
```
public abstract void setTenantId(String value)
```


Получает или задает идентификатор арендатора

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setTimeout(int value) {#setTimeout-int-}
```
public abstract void setTimeout(int value)
```


Получает или задает количество миллисекунд ожидания до истечения времени операции. Значение по умолчанию — 100 000 миллисекунд (100 секунд).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setTokenProvider(ITokenProvider value) {#setTokenProvider-com.aspose.email.ITokenProvider-}
```
public abstract void setTokenProvider(ITokenProvider value)
```


Получает или задаёт объект, позволяющий получить токен доступа OAuth.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [ITokenProvider](../../com.aspose.email/itokenprovider) |  |

### updateCalendarItem(MapiCalendar mapiCalendar) {#updateCalendarItem-com.aspose.email.MapiCalendar-}
```
public abstract MapiCalendar updateCalendarItem(MapiCalendar mapiCalendar)
```


Обновления MapiCalendar

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| mapiCalendar | [MapiCalendar](../../com.aspose.email/mapicalendar) | MapiCalendar для обновления |

**Returns:**
[MapiCalendar](../../com.aspose.email/mapicalendar) - Updated MapiCalendar
### updateCalendarItem(MapiCalendar mapiCalendar, UpdateSettings updateSettings) {#updateCalendarItem-com.aspose.email.MapiCalendar-com.aspose.email.UpdateSettings-}
```
public abstract MapiCalendar updateCalendarItem(MapiCalendar mapiCalendar, UpdateSettings updateSettings)
```


Обновления встречи

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| mapiCalendar | [MapiCalendar](../../com.aspose.email/mapicalendar) | MapiCalendar для обновления |
| updateSettings | [UpdateSettings](../../com.aspose.email/updatesettings) | Обновить настройки |

**Returns:**
[MapiCalendar](../../com.aspose.email/mapicalendar) - Updated MapiCalendar
### updateCategory(OutlookCategory category) {#updateCategory-com.aspose.email.OutlookCategory-}
```
public abstract OutlookCategory updateCategory(OutlookCategory category)
```


Обновляет предустановленную константу цвета для указанной категории

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| category | [OutlookCategory](../../com.aspose.email/outlookcategory) | Категория для обновления |

**Returns:**
[OutlookCategory](../../com.aspose.email/outlookcategory) - Category by which a user can group Outlook items such as messages and events
### updateContact(MapiContact contact) {#updateContact-com.aspose.email.MapiContact-}
```
public abstract MapiContact updateContact(MapiContact contact)
```


Обновления контакта

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contact | [MapiContact](../../com.aspose.email/mapicontact) | MapiContact для обновления |

**Returns:**
[MapiContact](../../com.aspose.email/mapicontact) - Updated contact
### updateFolder(GraphFolderInfo folderInfo) {#updateFolder-com.aspose.email.GraphFolderInfo-}
```
public abstract GraphFolderInfo updateFolder(GraphFolderInfo folderInfo)
```


Обновления папки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderInfo | [GraphFolderInfo](../../com.aspose.email/graphfolderinfo) | Папка для обновления |

**Returns:**
[GraphFolderInfo](../../com.aspose.email/graphfolderinfo) - Returns updated folder
### updateMessage(MailMessage message) {#updateMessage-com.aspose.email.MailMessage-}
```
public abstract MailMessage updateMessage(MailMessage message)
```


Обновления сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | MailMessage для обновления |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - Updated message
### updateMessage(MailMessage message, UpdateSettings updateSettings) {#updateMessage-com.aspose.email.MailMessage-com.aspose.email.UpdateSettings-}
```
public abstract MailMessage updateMessage(MailMessage message, UpdateSettings updateSettings)
```


Обновления сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | MailMessage для обновления |
| updateSettings | [UpdateSettings](../../com.aspose.email/updatesettings) | Обновить настройки |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - Updated message
### updateMessage(MapiMessage message) {#updateMessage-com.aspose.email.MapiMessage-}
```
public abstract MapiMessage updateMessage(MapiMessage message)
```


Обновления сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MapiMessage](../../com.aspose.email/mapimessage) | Mapi сообщение для обновления |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - Updated message
### updateMessage(MapiMessage message, UpdateSettings updateSettings) {#updateMessage-com.aspose.email.MapiMessage-com.aspose.email.UpdateSettings-}
```
public abstract MapiMessage updateMessage(MapiMessage message, UpdateSettings updateSettings)
```


Обновления сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MapiMessage](../../com.aspose.email/mapimessage) | Mapi сообщение для обновления |
| updateSettings | [UpdateSettings](../../com.aspose.email/updatesettings) | Обновить настройки |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - Updated message
### updateOverride(ClassificationOverride classificationOverride) {#updateOverride-com.aspose.email.ClassificationOverride-}
```
public abstract ClassificationOverride updateOverride(ClassificationOverride classificationOverride)
```


Измените поле classifyAs переопределения согласно указаниям. Этот метод нельзя использовать для изменения других полей экземпляра ClassificationOverride. Если переопределение существует для отправителя и отправитель изменяет своё отображаемое имя, вы можете использовать CreateOrUpdateOverride, чтобы принудительно обновить поле name в существующем переопределении. Если переопределение существует для отправителя и отправитель изменяет свой SMTP‑адрес, единственный способ «обновить» переопределение для этого отправителя — удалить существующее переопределение и создать новое с новым SMTP‑адресом. Разрешения: для вызова этого API требуется одно из следующих разрешений. Чтобы узнать больше, включая выбор разрешений, см. раздел Permissions. Делегированные (рабочая или учебная учётная запись) Mail.ReadWrite Делегированные (личная учётная запись Microsoft) Mail.ReadWrite Приложение Mail.ReadWrite

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| classificationOverride | [ClassificationOverride](../../com.aspose.email/classificationoverride) | Переопределение классификации для обновления |

**Returns:**
[ClassificationOverride](../../com.aspose.email/classificationoverride) - 
### updateRule(InboxRule rule) {#updateRule-com.aspose.email.InboxRule-}
```
public abstract InboxRule updateRule(InboxRule rule)
```


Измените записываемые свойства объекта messageRule и сохраните изменения. Разрешения: для вызова этого API требуется одно из следующих разрешений. Чтобы узнать больше, включая выбор разрешений, см. раздел Permissions. Делегированные (рабочая или учебная учётная запись) MailboxSettings.ReadWrite Делегированные (личная учётная запись Microsoft) MailboxSettings.ReadWrite Приложение MailboxSettings.ReadWrite

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| rule | [InboxRule](../../com.aspose.email/inboxrule) | Правило для обновления |

**Returns:**
[InboxRule](../../com.aspose.email/inboxrule) - Updated rule
### updateTask(MapiTask task) {#updateTask-com.aspose.email.MapiTask-}
```
public abstract MapiTask updateTask(MapiTask task)
```


Обновления Task

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| task | [MapiTask](../../com.aspose.email/mapitask) | MapiTask для обновления |

**Returns:**
[MapiTask](../../com.aspose.email/mapitask) - Updated MapiTask
### updateTask(MapiTask task, UpdateSettings updateSettings) {#updateTask-com.aspose.email.MapiTask-com.aspose.email.UpdateSettings-}
```
public abstract MapiTask updateTask(MapiTask task, UpdateSettings updateSettings)
```


Обновления Task

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| task | [MapiTask](../../com.aspose.email/mapitask) | MapiTask для обновления |
| updateSettings | [UpdateSettings](../../com.aspose.email/updatesettings) | Обновить настройки |

**Returns:**
[MapiTask](../../com.aspose.email/mapitask) - Updated MapiTask
### updateTaskList(GraphTaskListInfo taskList) {#updateTaskList-com.aspose.email.GraphTaskListInfo-}
```
public abstract GraphTaskListInfo updateTaskList(GraphTaskListInfo taskList)
```


Обновления TaskList.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| taskList | [GraphTaskListInfo](../../com.aspose.email/graphtasklistinfo) | TaskListInfo для обновления |

**Returns:**
[GraphTaskListInfo](../../com.aspose.email/graphtasklistinfo) - Returns updated TaskListInfo
