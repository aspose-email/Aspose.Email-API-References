---
title: "Класс Aspose::Email::Clients::Graph::IGraphClient"
linktitle: "IGraphClient"
articleTitle: "IGraphClient"
second_title: "Aspose.Email for C++"
description: "Представляет интерфейс для Graph REST клиента."
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.graph/igraphclient/
---

## IGraphClient class

Представляет интерфейс для Graph REST клиента.

## Методы

| Имя | Описание |
| --- | --- |
| [CopyFolder](./copyfolder/) | Копировать почтовую папку и её содержимое в другую почтовую папку. |
| [CopyMessage](./copymessage/) | Копировать сообщение в другую почтовую папку. |
| [CopyNotebook](./copynotebook/) | Копирует блокнот в папку Notebooks в целевой библиотеке Documents. Папка будет создана, если её нет. Для операций копирования следует асинхронный шаблон вызова: сначала вызывается действие Copy, затем опрашивается конечная точка операции для получения результата. Разрешения: для вызова этого API требуется одно из следующих разрешений. Делегированные (рабочая или учебная учётная запись) Notes.Create, Notes.ReadWrite, Notes.ReadWrite.All; Делегированные (личная учётная запись Microsoft) Notes.Create, Notes.ReadWrite; Приложение Notes.ReadWrite.All. |
| [CreateAttachment](./createattachment/) | Создаёт новое вложение для указанного элемента. |
| [CreateCalendarItem](./createcalendaritem/) | Создаёт MapiCalendar в указанном календаре. |
| [CreateCategory](./createcategory/) | Создаёт объект OutlookCategory в основной списке категорий пользователя. |
| [CreateContact](./createcontact/) | Создает контакт в указанной папке |
| [CreateFolder (2 overloads)](./createfolder/) | Создать новую папку. |
| [CreateMessage (2 overloads)](./createmessage/) | Создает сообщение в указанной папке |
| [CreateNotebook](./createnotebook/) | Создать новый блокнот OneNote. Разрешения Один из следующих разрешений требуется для вызова этого API. Делегированные (учетная запись работы или учебы) Notes.Create, Notes.ReadWrite, Notes.ReadWrite.All Делегированные (личная учетная запись Microsoft) Notes.Create, Notes.ReadWrite Приложение Notes.ReadWrite.All |
| [CreateOrUpdateOverride (2 overloads)](./createorupdateoverride/) | Создать переопределение для отправителя, идентифицированного SMTP-адресом. Будущие сообщения от этого SMTP-адреса будут постоянно классифицироваться согласно указанному переопределению. Примечание: |
| [CreateRule](./createrule/) | Создать правило сообщения, указав набор условий и действий. Outlook выполняет эти действия, если входящее сообщение во входящие пользователя соответствует указанным условиям. Разрешения: Один из следующих разрешений требуется для вызова этого API. Чтобы узнать больше, включая выбор разрешений, см. Разрешения. Делегированные (учетная запись работы или учебы) MailboxSettings.ReadWrite Делегированные (личная учетная запись Microsoft) MailboxSettings.ReadWrite Приложение MailboxSettings.ReadWrite |
| [CreateTask](./createtask/) | Создает задачу в указанной папке |
| [CreateTaskList](./createtasklist/) | Создает новый список задач. |
| [Delete](./delete/) | Удалить объект. |
| [DeleteAttachment](./deleteattachment/) | Удаляет вложение |
| [DeleteTaskList](./deletetasklist/) | Удалить список задач. |
| [FetchAttachment](./fetchattachment/) | Получает вложение по указанному идентификатору |
| [FetchCalendarItem](./fetchcalendaritem/) | Получает MapiCalendar по указанному идентификатору |
| [FetchCategory](./fetchcategory/) | Получить свойства и отношения указанного объекта outlookCategory. |
| [FetchContact](./fetchcontact/) | Получает MapiContact по указанному идентификатору |
| [FetchMessage](./fetchmessage/) | Получает сообщение по указанному идентификатору |
| [FetchNotebook](./fetchnotebook/) | Получить свойства и отношения объекта блокнота. Разрешения Один из следующих разрешений требуется для вызова этого API. Делегированные (учетная запись работы или учебы) Notes.Create, Notes.Read, Notes.ReadWrite, Notes.Read.All, Notes.ReadWrite.All Делегированные (личная учетная запись Microsoft) Notes.Create, Notes.Read, Notes.ReadWrite Приложение Notes.Read.All, Notes.ReadWrite.All |
| [FetchRule](./fetchrule/) | Получить свойства и отношения объекта правила сообщения. Разрешения Один из следующих разрешений требуется для вызова этого API. Чтобы узнать больше, включая выбор разрешений, см. Разрешения. Делегированные (учетная запись работы или учебы) MailboxSettings.Read Делегированные (личная учетная запись Microsoft) MailboxSettings.Read Приложение MailboxSettings.Read |
| [FetchTask](./fetchtask/) | Получает MapiTask по указанному идентификатору |
| [get_EndPoint](./get_endpoint/) | Получает конечную точку Microsoft Graph REST API. Если не указано, значение по умолчанию — "https://graph.microsoft.com". |
| [get_MultipleServicesTokenProvider](./get_multipleservicestokenprovider/) | Получает объект, позволяющий получить токен доступа OAuth. |
| [get_Proxy](./get_proxy/) | Получает данные для проксирования доступа к серверу Exchange. |
| [get_Resource](./get_resource/) | Получает тип ресурса. |
| [get_ResourceId](./get_resourceid/) | Получает идентификатор ресурса. Например, для пользователей это может быть основное имя пользователя (UPN) или идентификатор пользователя. |
| [get_TenantId](./get_tenantid/) | Получает идентификатор арендатора |
| [get_Timeout](./get_timeout/) | Получает количество миллисекунд, которое следует ждать до истечения времени операции. Значение по умолчанию — 100 000 миллисекунд (100 секунд). |
| [get_TokenProvider](./get_tokenprovider/) | Получает объект, позволяющий получить токен доступа OAuth. |
| [GetContactFolder](./getcontactfolder/) | Получает основную папку контактов. Этот метод требует, чтобы в основной папке контактов существовал хотя бы один контакт, иначе будет возвращено null. https://learn.microsoft.com/en-us/answers/questions/854621/how-to-get-folder-id-of-default-contacts-folder-wh |
| [GetFolder](./getfolder/) | Получает папку по идентификатору. |
| [GetOneNoteOperationStatus](./getonenoteoperationstatus/) | Получить статус длительной операции OneNote. Это относится к операциям, которые возвращают заголовок Operation-Location в ответе, таким как CopyNotebook, CopyToNotebook, CopyToSectionGroup и CopyToSection. Вы можете опрашивать конечную точку Operation-Location, пока свойство status не вернёт значение completed или failed. Если статус completed, свойство resourceLocation содержит URI конечной точки ресурса. Если статус failed, свойства error и @api.diagnostics предоставляют информацию об ошибке. |
| [GetTaskList](./gettasklist/) | Получает список задач по идентификатору. |
| [ListAttachments](./listattachments/) | Список вложений из исходного сообщения. |
| [ListCalendarItems](./listcalendaritems/) | Список MapiCalendar из календаря. |
| [ListCalendars](./listcalendars/) | Получить список элементов CalendarInfo. |
| [ListCategories](./listcategories/) | Получить все категории, определённые для пользователя. |
| [ListContactFolders](./listcontactfolders/) | Получить коллекцию дочерних папок в корневой папке контактов. |
| [ListContacts](./listcontacts/) | Вывести MapiContact из родительской папки. |
| [ListFolders (2 overloads)](./listfolders/) | Вывести папки из родительской папки, которые отображаются в обычных почтовых клиентах, например, входящие. |
| [ListMessages (2 overloads)](./listmessages/) | Вывести MessageInfo из родительской папки. |
| [ListNotebooks](./listnotebooks/) | Получить список объектов блокнота. Разрешения: для вызова этого API требуется одно из следующих разрешений. Делегированные (учётная запись работы или учебы) Notes.Create, Notes.Read, Notes.ReadWrite, Notes.Read.All, Notes.ReadWrite.All Делегированные (личная учётная запись Microsoft) Notes.Create, Notes.Read, Notes.ReadWrite Приложение Notes.Read.All, Notes.ReadWrite.All |
| [ListOverrides](./listoverrides/) | Получить переопределения, которые пользователь настроил для постоянной классификации сообщений от определённых отправителей определённым образом. Каждое переопределение соответствует SMTP‑адресу отправителя. Изначально у пользователя нет переопределений. Разрешения: для вызова этого API требуется одно из следующих разрешений. Подробнее, включая выбор разрешений, см. Разрешения. Делегированные (учётная запись работы или учебы) Mail.Read Делегированные (личная учётная запись Microsoft) Mail.Read Приложение Mail.Read |
| [ListRules](./listrules/) | Получить все объекты messageRule, определённые для входящих пользователя. Разрешения: для вызова этого API требуется одно из следующих разрешений. Подробнее, включая выбор разрешений, см. Разрешения. Делегированные (учётная запись работы или учебы) MailboxSettings.Read Делегированные (личная учётная запись Microsoft) MailboxSettings.Read Приложение MailboxSettings.Read |
| [ListTaskLists](./listtasklists/) | Вывести элементы TaskList. |
| [ListTasks](./listtasks/) | Вывести MapiTask из родительского TaskList. |
| [MoveFolder](./movefolder/) | Переместить почтовую папку и её содержимое в другую почтовую папку. |
| [MoveMessage](./movemessage/) | Переместить сообщение в другую почтовую папку. |
| [Send (4 overloads)](./send/) | Отправляет электронное сообщение |
| [SendAsMime](./sendasmime/) | Отправляет электронное сообщение в формате MIME |
| [set_EndPoint](./set_endpoint/) | Устанавливает конечную точку Microsoft Graph REST API. Если не указано, значение по умолчанию — "https://graph.microsoft.com". |
| [set_MultipleServicesTokenProvider](./set_multipleservicestokenprovider/) | Устанавливает объект, позволяющий получить токен доступа OAuth. |
| [set_Proxy](./set_proxy/) | Устанавливает данные для проксирования доступа к серверу Exchange. |
| [set_Resource](./set_resource/) | Устанавливает тип ресурса. |
| [set_ResourceId](./set_resourceid/) | Устанавливает идентификатор ресурса. Например, для пользователей это может быть основное имя пользователя (UPN) или идентификатор пользователя. |
| [set_TenantId](./set_tenantid/) | Устанавливает идентификатор арендатора |
| [set_Timeout](./set_timeout/) | Устанавливает количество миллисекунд, которое следует ждать до истечения времени операции. Значение по умолчанию — 100 000 миллисекунд (100 секунд). |
| [set_TokenProvider](./set_tokenprovider/) | Устанавливает объект, позволяющий получить токен доступа OAuth. |
| [SetRead](./setread/) | Пометить сообщение как прочитанное |
| [UpdateCalendarItem (2 overloads)](./updatecalendaritem/) | Обновляет MapiCalendar |
| [UpdateCategory](./updatecategory/) | Обновляет предустановленную цветовую константу для указанной категории |
| [UpdateContact](./updatecontact/) | Обновляет контакт |
| [UpdateFolder](./updatefolder/) | Обновляет папку. |
| [UpdateMessage (4 overloads)](./updatemessage/) | Обновляет сообщение |
| [UpdateOverride](./updateoverride/) | Изменить поле classifyAs переопределения согласно указанию. Этот метод нельзя использовать для изменения других полей экземпляра ClassificationOverride. Если переопределение существует для отправителя и отправитель меняет своё отображаемое имя, можно использовать CreateOrUpdateOverride, чтобы принудительно обновить поле name в существующем переопределении. Если переопределение существует для отправителя и отправитель меняет свой SMTP‑адрес, единственный способ «обновить» переопределение для этого отправителя — удалить существующее переопределение и создать новое с новым SMTP‑адресом. Разрешения: для вызова этого API требуется одно из следующих разрешений. Подробнее, включая выбор разрешений, см. Разрешения. Делегированные (учётная запись работы или учебы) Mail.ReadWrite Делегированные (личная учётная запись Microsoft) Mail.ReadWrite Приложение Mail.ReadWrite |
| [UpdateRule](./updaterule/) | Изменить записываемые свойства объекта messageRule и сохранить изменения. Разрешения: для вызова этого API требуется одно из следующих разрешений. Подробнее, включая выбор разрешений, см. Разрешения. Делегированные (учётная запись работы или учебы) MailboxSettings.ReadWrite Делегированные (личная учётная запись Microsoft) MailboxSettings.ReadWrite Приложение MailboxSettings.ReadWrite |
| [UpdateTask (2 overloads)](./updatetask/) | Обновляет задачу |
| [UpdateTaskList](./updatetasklist/) | Обновляет TaskList. |

