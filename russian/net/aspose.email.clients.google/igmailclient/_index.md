---
title: "Интерфейс IGmailClient"
second_title: "Aspose.Email для .NET справка по API"
description: "Интерфейс Aspose.Email.Clients.Google.IGmailClient. Представляет интерфейс клиента Gmail"
type: docs
weight: 14430
url: /ru/net/aspose.email.clients.google/igmailclient/
---
## IGmailClient interface

Представляет интерфейс клиента Gmail

```csharp
public interface IGmailClient : IBaseGmailClient
```

## Методы

| Имя | Описание |
| --- | --- |
| [AppendMessage](../../aspose.email.clients.google/igmailclient/appendmessage/#appendmessage)(MailMessage) | Непосредственно добавляет сообщение в INBOX, аналогично IMAP APPEND, обходя большинство сканирования и классификации. Не отправляет сообщение. |
| [AppendMessage](../../aspose.email.clients.google/igmailclient/appendmessage/#appendmessage_1)(MailMessage, string) | Непосредственно добавляет сообщение только в почтовый ящик этого пользователя, аналогично IMAP APPEND, обходя большинство сканирования и классификации. Не отправляет сообщение. |
| [ClearCalendar](../../aspose.email.clients.google/igmailclient/clearcalendar/)(string) | Очищает календарь. |
| [CreateAccessRule](../../aspose.email.clients.google/igmailclient/createaccessrule/)(string, AccessControlRule) | Создает правило доступа |
| [CreateAppointment](../../aspose.email.clients.google/igmailclient/createappointment/)(string, Appointment) | Создает встречу. |
| [CreateCalendar](../../aspose.email.clients.google/igmailclient/createcalendar/#createcalendar)(Calendar) | Создает календарь. |
| [CreateCalendar](../../aspose.email.clients.google/igmailclient/createcalendar/#createcalendar_1)(Calendar, bool) | Создает календарь. |
| [CreateContact](../../aspose.email.clients.google/igmailclient/createcontact/#createcontact)(Contact) | Создает контакт для указанного email |
| [CreateContact](../../aspose.email.clients.google/igmailclient/createcontact/#createcontact_1)(Contact, string) | Создает контакт для указанного email |
| [CreateContactPhoto](../../aspose.email.clients.google/igmailclient/createcontactphoto/)(Contact, byte[]) | Создает фото контакта. |
| [CreateFilter](../../aspose.email.clients.google/igmailclient/createfilter/)(Filter) | Создает фильтр. |
| [DeleteAccessRule](../../aspose.email.clients.google/igmailclient/deleteaccessrule/)(string, string) | Удаляет правило доступа. |
| [DeleteAppointment](../../aspose.email.clients.google/igmailclient/deleteappointment/)(string, string) | Удаляет встречу. |
| [DeleteCalendar](../../aspose.email.clients.google/igmailclient/deletecalendar/)(string) | Удаляет календарь. |
| [DeleteContact](../../aspose.email.clients.google/igmailclient/deletecontact/)(string) | Удаляет указанный контакт |
| [DeleteContactPhoto](../../aspose.email.clients.google/igmailclient/deletecontactphoto/)(ContactPhoto) | Удаляет фотографию контакта |
| [DeleteExtCalendar](../../aspose.email.clients.google/igmailclient/deleteextcalendar/)(string) | Удаляет расширенный календарь. |
| [DeleteFilter](../../aspose.email.clients.google/igmailclient/deletefilter/)(string) | Немедленно и безвозвратно удаляет указанный фильтр. |
| [DeleteMessage](../../aspose.email.clients.google/igmailclient/deletemessage/#deletemessage)(string) | Немедленно и безвозвратно удаляет указанное сообщение. Эта операция не может быть отменена. Предпочтительно переопределить метод DeleteMessage с параметром moveToTrash. |
| [DeleteMessage](../../aspose.email.clients.google/igmailclient/deletemessage/#deletemessage_1)(string, bool) | Перемещает указанное сообщение в корзину, если moveToTrash истинно, или безвозвратно удаляет, если ложно. |
| [FetchAccessRule](../../aspose.email.clients.google/igmailclient/fetchaccessrule/)(string, string) | Получает правило доступа |
| [FetchAppointment](../../aspose.email.clients.google/igmailclient/fetchappointment/)(string, string) | Получает встречу по идентификатору. |
| [FetchCalendar](../../aspose.email.clients.google/igmailclient/fetchcalendar/)(string) | Получает календарь по идентификатору. |
| [FetchMessage](../../aspose.email.clients.google/igmailclient/fetchmessage/)(string) | Получает указанное сообщение. |
| [GetAllContacts](../../aspose.email.clients.google/igmailclient/getallcontacts/)() | Получает все контакты. |
| [GetAllGroups](../../aspose.email.clients.google/igmailclient/getallgroups/)() | Получает все группы контактов. |
| [GetColors](../../aspose.email.clients.google/igmailclient/getcolors/)() | Получает информацию о цвете |
| [GetContact](../../aspose.email.clients.google/igmailclient/getcontact/#getcontact)(Contact) | Контакт для обновления[`Contact`](../../aspose.email.personalinfo/contact/) объект, который представляет контакт Gmail, когда операция не удалась |
| [GetContact](../../aspose.email.clients.google/igmailclient/getcontact/#getcontact_1)(string) | Получает контакт |
| [GetContactsFromGroup](../../aspose.email.clients.google/igmailclient/getcontactsfromgroup/)(string) | Получает контакты, принадлежащие указанной группе. |
| [GetFilter](../../aspose.email.clients.google/igmailclient/getfilter/)(string) | Получает фильтр. |
| [GetFreebusyInfo](../../aspose.email.clients.google/igmailclient/getfreebusyinfo/)(FreebusyQuery) | Получает информацию о занятости/свободном времени |
| [GetPhoto](../../aspose.email.clients.google/igmailclient/getphoto/#getphoto)(ContactPhoto) | Получает фотографию контакта |
| [GetPhoto](../../aspose.email.clients.google/igmailclient/getphoto/#getphoto_1)(string) | Получает фотографию контакта |
| [GetSetting](../../aspose.email.clients.google/igmailclient/getsetting/)(string) | Получает настройки по имени |
| [GetSettings](../../aspose.email.clients.google/igmailclient/getsettings/)() | Получает словарь настроек |
| [ImportAppointment](../../aspose.email.clients.google/igmailclient/importappointment/)(string, Appointment) | Импортирует встречу в календарь |
| [ListAccessRules](../../aspose.email.clients.google/igmailclient/listaccessrules/)(string) | Получает список правил доступа |
| [ListAppointmentInstances](../../aspose.email.clients.google/igmailclient/listappointmentinstances/)(string, string) | Получает список экземпляров встреч для календаря. |
| [ListAppointments](../../aspose.email.clients.google/igmailclient/listappointments/)(string) | Получает список назначений для календаря. |
| [ListCalendars](../../aspose.email.clients.google/igmailclient/listcalendars/#listcalendars)() | Получает массив календарей. |
| [ListCalendars](../../aspose.email.clients.google/igmailclient/listcalendars/#listcalendars_1)(AccessRole, bool) | Получает массив календарей. |
| [ListFilters](../../aspose.email.clients.google/igmailclient/listfilters/)() | Перечисляет фильтры сообщений пользователя Gmail. |
| [ListMessages](../../aspose.email.clients.google/igmailclient/listmessages/)() | Перечисляет сообщения во входящих пользователя. |
| [MoveAppointment](../../aspose.email.clients.google/igmailclient/moveappointment/#moveappointment)(string, string, string) | Перемещает назначение в другой календарь. |
| [MoveAppointment](../../aspose.email.clients.google/igmailclient/moveappointment/#moveappointment_1)(string, string, string, bool) | Перемещает назначение в другой календарь. |
| [SendMessage](../../aspose.email.clients.google/igmailclient/sendmessage/)(MailMessage) | Отправляет указанное сообщение получателям в полях To, Cc и Bcc. |
| [UpdateAccessRule](../../aspose.email.clients.google/igmailclient/updateaccessrule/)(string, AccessControlRule) | Обновляет правило доступа |
| [UpdateAppointment](../../aspose.email.clients.google/igmailclient/updateappointment/)(string, Appointment) | Обновляет назначение. |
| [UpdateCalendar](../../aspose.email.clients.google/igmailclient/updatecalendar/#updatecalendar)(Calendar) | Обновляет календарь |
| [UpdateCalendar](../../aspose.email.clients.google/igmailclient/updatecalendar/#updatecalendar_1)(Calendar, bool) | Обновляет календарь |
| [UpdateContact](../../aspose.email.clients.google/igmailclient/updatecontact/)(Contact) | Обновляет контакт |
| [UpdateContactPhoto](../../aspose.email.clients.google/igmailclient/updatecontactphoto/)(ContactPhoto) | Создаёт или обновляет фотографию контакта |

### См. также

* interface [IBaseGmailClient](../ibasegmailclient/)
* namespace [Aspose.Email.Clients.Google](../../aspose.email.clients.google/)
* assembly [Aspose.Email](../../)


