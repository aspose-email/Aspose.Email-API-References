---
title: "Интерфейс IGmailClientAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Интерфейс Aspose.Email.Clients.Google.IGmailClientAsync. Представляет интерфейс с асинхронными операциями для клиента Gmail"
type: docs
weight: 14440
url: /ru/net/aspose.email.clients.google/igmailclientasync/
---
## IGmailClientAsync interface

Представляет интерфейс с асинхронными операциями для клиента Gmail.

```csharp
public interface IGmailClientAsync : IGmailClient
```

## Методы

| Имя | Описание |
| --- | --- |
| [AppendMessageAsync](../../aspose.email.clients.google/igmailclientasync/appendmessageasync/#appendmessageasync_1)(MailMessage, CancellationToken) | Асинхронно добавляет сообщение к метке "INBOX" по умолчанию. |
| [AppendMessageAsync](../../aspose.email.clients.google/igmailclientasync/appendmessageasync/#appendmessageasync)(MailMessage, string, CancellationToken) | Асинхронно добавляет сообщение к указанной метке. |
| [ClearCalendarAsync](../../aspose.email.clients.google/igmailclientasync/clearcalendarasync/)(string, CancellationToken) | Асинхронно очищает все события из указанного календаря. |
| [CreateAccessRuleAsync](../../aspose.email.clients.google/igmailclientasync/createaccessruleasync/)(string, AccessControlRule, CancellationToken) | Асинхронно создает правило контроля доступа для календаря. |
| [CreateAppointmentAsync](../../aspose.email.clients.google/igmailclientasync/createappointmentasync/)(string, Appointment, CancellationToken) | Асинхронно создает встречу в указанном календаре. |
| [CreateCalendarAsync](../../aspose.email.clients.google/igmailclientasync/createcalendarasync/#createcalendarasync)(Calendar, CancellationToken) | Асинхронно создает календарь. |
| [CreateCalendarAsync](../../aspose.email.clients.google/igmailclientasync/createcalendarasync/#createcalendarasync_1)(Calendar, bool, CancellationToken) | Асинхронно создает календарь и, при желании, расширенный календарь. |
| [CreateContactAsync](../../aspose.email.clients.google/igmailclientasync/createcontactasync/#createcontactasync_1)(Contact, CancellationToken) | Асинхронно создает контакт, используя адрес электронной почты по умолчанию. |
| [CreateContactAsync](../../aspose.email.clients.google/igmailclientasync/createcontactasync/#createcontactasync)(Contact, string, CancellationToken) | Асинхронно создает контакт с указанным адресом электронной почты. |
| [CreateContactPhotoAsync](../../aspose.email.clients.google/igmailclientasync/createcontactphotoasync/)(Contact, byte[], CancellationToken) | Асинхронно создает фотографию контакта. |
| [CreateExtCalendarAsync](../../aspose.email.clients.google/igmailclientasync/createextcalendarasync/#createextcalendarasync_1)(ExtendedCalendar, CancellationToken) | Асинхронно создает расширенный календарь. |
| [CreateExtCalendarAsync](../../aspose.email.clients.google/igmailclientasync/createextcalendarasync/#createextcalendarasync)(ExtendedCalendar, bool, CancellationToken) | Асинхронно создает расширенный календарь с опцией формата цвета. |
| [CreateFilterAsync](../../aspose.email.clients.google/igmailclientasync/createfilterasync/)(Filter, CancellationToken) | Асинхронно создает фильтр Gmail. |
| [DeleteAccessRuleAsync](../../aspose.email.clients.google/igmailclientasync/deleteaccessruleasync/)(string, string, CancellationToken) | Асинхронно удаляет правило контроля доступа из календаря. |
| [DeleteAppointmentAsync](../../aspose.email.clients.google/igmailclientasync/deleteappointmentasync/)(string, string, CancellationToken) | Асинхронно удаляет встречу из указанного календаря. |
| [DeleteCalendarAsync](../../aspose.email.clients.google/igmailclientasync/deletecalendarasync/)(string, CancellationToken) | Асинхронно удаляет календарь по его идентификатору. |
| [DeleteContactAsync](../../aspose.email.clients.google/igmailclientasync/deletecontactasync/)(string, CancellationToken) | Асинхронно удаляет контакт по его URI. |
| [DeleteContactPhotoAsync](../../aspose.email.clients.google/igmailclientasync/deletecontactphotoasync/)(ContactPhoto, CancellationToken) | Асинхронно удаляет фотографию контакта. |
| [DeleteExtCalendarAsync](../../aspose.email.clients.google/igmailclientasync/deleteextcalendarasync/)(string, CancellationToken) | Асинхронно удаляет расширенный календарь по его идентификатору. |
| [DeleteFilterAsync](../../aspose.email.clients.google/igmailclientasync/deletefilterasync/)(string, CancellationToken) | Асинхронно удаляет фильтр Gmail по его идентификатору. |
| [DeleteMessageAsync](../../aspose.email.clients.google/igmailclientasync/deletemessageasync/#deletemessageasync_1)(string, CancellationToken) | Асинхронно удаляет сообщение по его идентификатору, перемещая его в корзину по умолчанию. |
| [DeleteMessageAsync](../../aspose.email.clients.google/igmailclientasync/deletemessageasync/#deletemessageasync)(string, bool, CancellationToken) | Асинхронно удаляет сообщение по его идентификатору, с возможностью перемещения в корзину. |
| [FetchAccessRuleAsync](../../aspose.email.clients.google/igmailclientasync/fetchaccessruleasync/)(string, string, CancellationToken) | Асинхронно получает правило контроля доступа по его идентификатору из календаря. |
| [FetchAppointmentAsync](../../aspose.email.clients.google/igmailclientasync/fetchappointmentasync/)(string, string, CancellationToken) | Асинхронно получает встречу по её идентификатору из указанного календаря. |
| [FetchCalendar2Async](../../aspose.email.clients.google/igmailclientasync/fetchcalendar2async/)(string, CancellationToken) | Асинхронно получает календарь по его идентификатору. |
| [FetchCalendarAsync](../../aspose.email.clients.google/igmailclientasync/fetchcalendarasync/)(string, CancellationToken) | Асинхронно получает расширенный календарь по его идентификатору. |
| [FetchExtCalendarAsync](../../aspose.email.clients.google/igmailclientasync/fetchextcalendarasync/)(string, CancellationToken) | Асинхронно получает расширенный календарь по его идентификатору. |
| [FetchMessageAsync](../../aspose.email.clients.google/igmailclientasync/fetchmessageasync/)(string, CancellationToken) | Асинхронно получает сообщение Gmail по его идентификатору. |
| [GetAllContactsAsync](../../aspose.email.clients.google/igmailclientasync/getallcontactsasync/)(CancellationToken) | Асинхронно извлекает все контакты пользователя. |
| [GetAllGroupsAsync](../../aspose.email.clients.google/igmailclientasync/getallgroupsasync/)(CancellationToken) | Асинхронно извлекает все группы контактов пользователя. |
| [GetColorsAsync](../../aspose.email.clients.google/igmailclientasync/getcolorsasync/)(CancellationToken) | Асинхронно извлекает информацию о цветах пользователя. |
| [GetContactAsync](../../aspose.email.clients.google/igmailclientasync/getcontactasync/#getcontactasync)(Contact, CancellationToken) | Асинхронно извлекает контакт по его объекту. |
| [GetContactAsync](../../aspose.email.clients.google/igmailclientasync/getcontactasync/#getcontactasync_1)(string, CancellationToken) | Асинхронно извлекает контакт по его URI. |
| [GetContactsFromGroupAsync](../../aspose.email.clients.google/igmailclientasync/getcontactsfromgroupasync/#getcontactsfromgroupasync)(GoogleContactGroup, CancellationToken) | Асинхронно извлекает контакты из группы контактов. |
| [GetContactsFromGroupAsync](../../aspose.email.clients.google/igmailclientasync/getcontactsfromgroupasync/#getcontactsfromgroupasync_1)(string, CancellationToken) | Асинхронно извлекает контакты из группы контактов по идентификатору группы. |
| [GetFilterAsync](../../aspose.email.clients.google/igmailclientasync/getfilterasync/)(string, CancellationToken) | Асинхронно извлекает фильтр Gmail по его идентификатору. |
| [GetFreebusyInfoAsync](../../aspose.email.clients.google/igmailclientasync/getfreebusyinfoasync/)(FreebusyQuery, CancellationToken) | Асинхронно извлекает информацию о занятости/свободном времени для указанного запроса. |
| [GetSettingAsync](../../aspose.email.clients.google/igmailclientasync/getsettingasync/)(string, CancellationToken) | Асинхронно извлекает конкретную настройку по имени. |
| [GetSettingsAsync](../../aspose.email.clients.google/igmailclientasync/getsettingsasync/)(CancellationToken) | Асинхронно извлекает все настройки пользователя. |
| [ImportAppointmentAsync](../../aspose.email.clients.google/igmailclientasync/importappointmentasync/)(string, Appointment, CancellationToken) | Асинхронно импортирует встречу в указанный календарь. |
| [ListAccessRulesAsync](../../aspose.email.clients.google/igmailclientasync/listaccessrulesasync/)(string, CancellationToken) | Асинхронно извлекает все правила контроля доступа для календаря. |
| [ListAppointmentInstancesAsync](../../aspose.email.clients.google/igmailclientasync/listappointmentinstancesasync/)(string, string, CancellationToken) | Асинхронно извлекает все экземпляры повторяющейся встречи. |
| [ListAppointmentsAsync](../../aspose.email.clients.google/igmailclientasync/listappointmentsasync/)(string, CancellationToken) | Асинхронно извлекает все встречи из указанного календаря. |
| [ListCalendarsAsync](../../aspose.email.clients.google/igmailclientasync/listcalendarsasync/#listcalendarsasync_1)(CancellationToken) | Асинхронно извлекает список календарей пользователя. |
| [ListCalendarsAsync](../../aspose.email.clients.google/igmailclientasync/listcalendarsasync/#listcalendarsasync)(AccessRole, bool, CancellationToken) | Асинхронно извлекает список календарей пользователя. |
| [ListFiltersAsync](../../aspose.email.clients.google/igmailclientasync/listfiltersasync/)(CancellationToken) | Асинхронно извлекает список фильтров Gmail. |
| [ListMessagesAsync](../../aspose.email.clients.google/igmailclientasync/listmessagesasync/)(CancellationToken) | Асинхронно получает список сообщений Gmail. |
| [MoveAppointmentAsync](../../aspose.email.clients.google/igmailclientasync/moveappointmentasync/#moveappointmentasync_1)(string, string, string, CancellationToken) | Асинхронно перемещает встречу в другой календарь. |
| [MoveAppointmentAsync](../../aspose.email.clients.google/igmailclientasync/moveappointmentasync/#moveappointmentasync)(string, string, string, bool, CancellationToken) | Асинхронно перемещает встречу в другой календарь с опцией уведомления. |
| [SendMessageAsync](../../aspose.email.clients.google/igmailclientasync/sendmessageasync/)(MailMessage, CancellationToken) | Асинхронно отправляет сообщение Gmail. |
| [UpdateAccessRuleAsync](../../aspose.email.clients.google/igmailclientasync/updateaccessruleasync/)(string, AccessControlRule, CancellationToken) | Асинхронно обновляет правило контроля доступа для календаря. |
| [UpdateAppointmentAsync](../../aspose.email.clients.google/igmailclientasync/updateappointmentasync/)(string, Appointment, CancellationToken) | Асинхронно обновляет встречу в указанном календаре. |
| [UpdateCalendarAsync](../../aspose.email.clients.google/igmailclientasync/updatecalendarasync/)(Calendar, CancellationToken) | Асинхронно обновляет календарь. |
| [UpdateContactAsync](../../aspose.email.clients.google/igmailclientasync/updatecontactasync/)(Contact, CancellationToken) | Асинхронно обновляет контакт. |
| [UpdateContactPhotoAsync](../../aspose.email.clients.google/igmailclientasync/updatecontactphotoasync/)(ContactPhoto, CancellationToken) | Асинхронно обновляет фото контакта. |
| [UpdateExtCalendarAsync](../../aspose.email.clients.google/igmailclientasync/updateextcalendarasync/#updateextcalendarasync_1)(ExtendedCalendar, CancellationToken) | Асинхронно обновляет расширенный календарь. |
| [UpdateExtCalendarAsync](../../aspose.email.clients.google/igmailclientasync/updateextcalendarasync/#updateextcalendarasync)(ExtendedCalendar, bool, CancellationToken) | Асинхронно обновляет расширенный календарь с опцией цветового формата. |

### См. также

* interface [IGmailClient](../igmailclient/)
* namespace [Aspose.Email.Clients.Google](../../aspose.email.clients.google/)
* assembly [Aspose.Email](../../)


