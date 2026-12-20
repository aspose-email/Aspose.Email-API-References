---
title: "接口 IGmailClient"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Google.IGmailClient 接口。表示 Gmail 客户端的接口"
type: docs
weight: 14430
url: /zh/net/aspose.email.clients.google/igmailclient/
---
## IGmailClient interface

表示 Gmail 客户端的接口

```csharp
public interface IGmailClient : IBaseGmailClient
```

## 方法

| 名称 | 描述 |
| --- | --- |
| [AppendMessage](../../aspose.email.clients.google/igmailclient/appendmessage/#appendmessage)(MailMessage) | 直接将消息追加到 INBOX，类似于 IMAP APPEND，绕过大多数扫描和分类。不会发送消息。 |
| [AppendMessage](../../aspose.email.clients.google/igmailclient/appendmessage/#appendmessage_1)(MailMessage, string) | 直接将消息追加到仅此用户的邮箱，类似于 IMAP APPEND，绕过大多数扫描和分类。不会发送消息。 |
| [ClearCalendar](../../aspose.email.clients.google/igmailclient/clearcalendar/)(string) | 清除日历。 |
| [CreateAccessRule](../../aspose.email.clients.google/igmailclient/createaccessrule/)(string, AccessControlRule) | 创建访问规则 |
| [CreateAppointment](../../aspose.email.clients.google/igmailclient/createappointment/)(string, Appointment) | 创建约会。 |
| [CreateCalendar](../../aspose.email.clients.google/igmailclient/createcalendar/#createcalendar)(Calendar) | 创建日历。 |
| [CreateCalendar](../../aspose.email.clients.google/igmailclient/createcalendar/#createcalendar_1)(Calendar, bool) | 创建日历。 |
| [CreateContact](../../aspose.email.clients.google/igmailclient/createcontact/#createcontact)(Contact) | 为指定的电子邮件创建联系人 |
| [CreateContact](../../aspose.email.clients.google/igmailclient/createcontact/#createcontact_1)(Contact, string) | 为指定的电子邮件创建联系人 |
| [CreateContactPhoto](../../aspose.email.clients.google/igmailclient/createcontactphoto/)(Contact, byte[]) | 创建联系人照片 |
| [CreateFilter](../../aspose.email.clients.google/igmailclient/createfilter/)(Filter) | 创建筛选器。 |
| [DeleteAccessRule](../../aspose.email.clients.google/igmailclient/deleteaccessrule/)(string, string) | 删除访问规则 |
| [DeleteAppointment](../../aspose.email.clients.google/igmailclient/deleteappointment/)(string, string) | 删除约会。 |
| [DeleteCalendar](../../aspose.email.clients.google/igmailclient/deletecalendar/)(string) | 删除日历。 |
| [DeleteContact](../../aspose.email.clients.google/igmailclient/deletecontact/)(string) | 删除指定的联系人 |
| [DeleteContactPhoto](../../aspose.email.clients.google/igmailclient/deletecontactphoto/)(ContactPhoto) | 删除联系人照片 |
| [DeleteExtCalendar](../../aspose.email.clients.google/igmailclient/deleteextcalendar/)(string) | 删除扩展日历。 |
| [DeleteFilter](../../aspose.email.clients.google/igmailclient/deletefilter/)(string) | 立即并永久删除指定的筛选器。 |
| [DeleteMessage](../../aspose.email.clients.google/igmailclient/deletemessage/#deletemessage)(string) | 立即并永久删除指定的消息。此操作无法撤销。建议改用带参数 moveToTrash 的重写方法 DeleteMessage。 |
| [DeleteMessage](../../aspose.email.clients.google/igmailclient/deletemessage/#deletemessage_1)(string, bool) | 如果 moveToTrash 为 true，则将指定的消息移动到垃圾箱；如果为 false，则永久删除。 |
| [FetchAccessRule](../../aspose.email.clients.google/igmailclient/fetchaccessrule/)(string, string) | 获取访问规则 |
| [FetchAppointment](../../aspose.email.clients.google/igmailclient/fetchappointment/)(string, string) | 按标识获取约会。 |
| [FetchCalendar](../../aspose.email.clients.google/igmailclient/fetchcalendar/)(string) | 按标识获取日历。 |
| [FetchMessage](../../aspose.email.clients.google/igmailclient/fetchmessage/)(string) | 获取指定的消息。 |
| [GetAllContacts](../../aspose.email.clients.google/igmailclient/getallcontacts/)() | 获取所有联系人。 |
| [GetAllGroups](../../aspose.email.clients.google/igmailclient/getallgroups/)() | 获取所有联系人组。 |
| [GetColors](../../aspose.email.clients.google/igmailclient/getcolors/)() | 获取颜色信息 |
| [GetContact](../../aspose.email.clients.google/igmailclient/getcontact/#getcontact)(Contact) | 在操作失败时，用于刷新[`Contact`](../../aspose.email.personalinfo/contact/)对象的联系人，该对象表示 Gmail 的联系人 |
| [GetContact](../../aspose.email.clients.google/igmailclient/getcontact/#getcontact_1)(string) | 获取联系人 |
| [GetContactsFromGroup](../../aspose.email.clients.google/igmailclient/getcontactsfromgroup/)(string) | 获取属于指定组的联系人。 |
| [GetFilter](../../aspose.email.clients.google/igmailclient/getfilter/)(string) | 获取过滤器。 |
| [GetFreebusyInfo](../../aspose.email.clients.google/igmailclient/getfreebusyinfo/)(FreebusyQuery) | 获取空闲/忙碌信息 |
| [GetPhoto](../../aspose.email.clients.google/igmailclient/getphoto/#getphoto)(ContactPhoto) | 获取联系人照片 |
| [GetPhoto](../../aspose.email.clients.google/igmailclient/getphoto/#getphoto_1)(string) | 获取联系人照片 |
| [GetSetting](../../aspose.email.clients.google/igmailclient/getsetting/)(string) | 按名称获取设置 |
| [GetSettings](../../aspose.email.clients.google/igmailclient/getsettings/)() | 获取设置字典 |
| [ImportAppointment](../../aspose.email.clients.google/igmailclient/importappointment/)(string, Appointment) | 将约会导入日历 |
| [ListAccessRules](../../aspose.email.clients.google/igmailclient/listaccessrules/)(string) | 获取访问规则列表 |
| [ListAppointmentInstances](../../aspose.email.clients.google/igmailclient/listappointmentinstances/)(string, string) | 获取日历中约会实例的列表。 |
| [ListAppointments](../../aspose.email.clients.google/igmailclient/listappointments/)(string) | 获取日历中约会的列表。 |
| [ListCalendars](../../aspose.email.clients.google/igmailclient/listcalendars/#listcalendars)() | 获取日历数组。 |
| [ListCalendars](../../aspose.email.clients.google/igmailclient/listcalendars/#listcalendars_1)(AccessRole, bool) | 获取日历数组。 |
| [ListFilters](../../aspose.email.clients.google/igmailclient/listfilters/)() | 列出 Gmail 用户的消息过滤器。 |
| [ListMessages](../../aspose.email.clients.google/igmailclient/listmessages/)() | 列出用户邮箱中的消息。 |
| [MoveAppointment](../../aspose.email.clients.google/igmailclient/moveappointment/#moveappointment)(string, string, string) | 将约会移动到另一个日历。 |
| [MoveAppointment](../../aspose.email.clients.google/igmailclient/moveappointment/#moveappointment_1)(string, string, string, bool) | 将约会移动到另一个日历。 |
| [SendMessage](../../aspose.email.clients.google/igmailclient/sendmessage/)(MailMessage) | 将指定的消息发送给收件人（To、Cc 和 Bcc 标头中的收件人）。 |
| [UpdateAccessRule](../../aspose.email.clients.google/igmailclient/updateaccessrule/)(string, AccessControlRule) | 更新访问规则 |
| [UpdateAppointment](../../aspose.email.clients.google/igmailclient/updateappointment/)(string, Appointment) | 更新约会。 |
| [UpdateCalendar](../../aspose.email.clients.google/igmailclient/updatecalendar/#updatecalendar)(Calendar) | 更新日历 |
| [UpdateCalendar](../../aspose.email.clients.google/igmailclient/updatecalendar/#updatecalendar_1)(Calendar, bool) | 更新日历 |
| [UpdateContact](../../aspose.email.clients.google/igmailclient/updatecontact/)(Contact) | 更新联系人 |
| [UpdateContactPhoto](../../aspose.email.clients.google/igmailclient/updatecontactphoto/)(ContactPhoto) | 创建或更新联系人照片 |

### 另请参见

* interface [IBaseGmailClient](../ibasegmailclient/)
* namespace [Aspose.Email.Clients.Google](../../aspose.email.clients.google/)
* assembly [Aspose.Email](../../)


