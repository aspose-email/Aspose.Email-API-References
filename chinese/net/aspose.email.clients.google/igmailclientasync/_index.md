---
title: "接口 IGmailClientAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Google.IGmailClientAsync 接口。表示用于 Gmail 客户端的异步操作接口。"
type: docs
weight: 14440
url: /zh/net/aspose.email.clients.google/igmailclientasync/
---
## IGmailClientAsync interface

表示具有异步操作的 Gmail 客户端接口。

```csharp
public interface IGmailClientAsync : IGmailClient
```

## 方法

| 名称 | 描述 |
| --- | --- |
| [AppendMessageAsync](../../aspose.email.clients.google/igmailclientasync/appendmessageasync/#appendmessageasync_1)(MailMessage, CancellationToken) | 异步将消息追加到默认的 "INBOX" 标签。 |
| [AppendMessageAsync](../../aspose.email.clients.google/igmailclientasync/appendmessageasync/#appendmessageasync)(MailMessage, string, CancellationToken) | 异步将消息追加到指定的标签。 |
| [ClearCalendarAsync](../../aspose.email.clients.google/igmailclientasync/clearcalendarasync/)(string, CancellationToken) | 异步清除指定日历中的所有事件。 |
| [CreateAccessRuleAsync](../../aspose.email.clients.google/igmailclientasync/createaccessruleasync/)(string, AccessControlRule, CancellationToken) | 异步为日历创建访问控制规则。 |
| [CreateAppointmentAsync](../../aspose.email.clients.google/igmailclientasync/createappointmentasync/)(string, Appointment, CancellationToken) | 异步在指定的日历中创建约会。 |
| [CreateCalendarAsync](../../aspose.email.clients.google/igmailclientasync/createcalendarasync/#createcalendarasync)(Calendar, CancellationToken) | 异步创建日历。 |
| [CreateCalendarAsync](../../aspose.email.clients.google/igmailclientasync/createcalendarasync/#createcalendarasync_1)(Calendar, bool, CancellationToken) | 异步创建日历，并可选创建扩展日历。 |
| [CreateContactAsync](../../aspose.email.clients.google/igmailclientasync/createcontactasync/#createcontactasync_1)(Contact, CancellationToken) | 异步使用默认电子邮件地址创建联系人。 |
| [CreateContactAsync](../../aspose.email.clients.google/igmailclientasync/createcontactasync/#createcontactasync)(Contact, string, CancellationToken) | 异步使用指定的电子邮件地址创建联系人。 |
| [CreateContactPhotoAsync](../../aspose.email.clients.google/igmailclientasync/createcontactphotoasync/)(Contact, byte[], CancellationToken) | 异步创建联系人照片。 |
| [CreateExtCalendarAsync](../../aspose.email.clients.google/igmailclientasync/createextcalendarasync/#createextcalendarasync_1)(ExtendedCalendar, CancellationToken) | 异步创建扩展日历。 |
| [CreateExtCalendarAsync](../../aspose.email.clients.google/igmailclientasync/createextcalendarasync/#createextcalendarasync)(ExtendedCalendar, bool, CancellationToken) | 异步创建带颜色格式选项的扩展日历。 |
| [CreateFilterAsync](../../aspose.email.clients.google/igmailclientasync/createfilterasync/)(Filter, CancellationToken) | 异步创建 Gmail 过滤器。 |
| [DeleteAccessRuleAsync](../../aspose.email.clients.google/igmailclientasync/deleteaccessruleasync/)(string, string, CancellationToken) | 异步从日历中删除访问控制规则。 |
| [DeleteAppointmentAsync](../../aspose.email.clients.google/igmailclientasync/deleteappointmentasync/)(string, string, CancellationToken) | 异步从指定的日历中删除约会。 |
| [DeleteCalendarAsync](../../aspose.email.clients.google/igmailclientasync/deletecalendarasync/)(string, CancellationToken) | 异步按 ID 删除日历。 |
| [DeleteContactAsync](../../aspose.email.clients.google/igmailclientasync/deletecontactasync/)(string, CancellationToken) | 异步按 URI 删除联系人。 |
| [DeleteContactPhotoAsync](../../aspose.email.clients.google/igmailclientasync/deletecontactphotoasync/)(ContactPhoto, CancellationToken) | 异步删除联系人照片。 |
| [DeleteExtCalendarAsync](../../aspose.email.clients.google/igmailclientasync/deleteextcalendarasync/)(string, CancellationToken) | 异步按 ID 删除扩展日历。 |
| [DeleteFilterAsync](../../aspose.email.clients.google/igmailclientasync/deletefilterasync/)(string, CancellationToken) | 异步按 ID 删除 Gmail 过滤器。 |
| [DeleteMessageAsync](../../aspose.email.clients.google/igmailclientasync/deletemessageasync/#deletemessageasync_1)(string, CancellationToken) | 异步按 ID 删除消息，默认将其移动到垃圾箱。 |
| [DeleteMessageAsync](../../aspose.email.clients.google/igmailclientasync/deletemessageasync/#deletemessageasync)(string, bool, CancellationToken) | 异步按 ID 删除消息，可选择移动到垃圾箱。 |
| [FetchAccessRuleAsync](../../aspose.email.clients.google/igmailclientasync/fetchaccessruleasync/)(string, string, CancellationToken) | 异步从日历中按 ID 获取访问控制规则。 |
| [FetchAppointmentAsync](../../aspose.email.clients.google/igmailclientasync/fetchappointmentasync/)(string, string, CancellationToken) | 异步从指定的日历中按 ID 获取约会。 |
| [FetchCalendar2Async](../../aspose.email.clients.google/igmailclientasync/fetchcalendar2async/)(string, CancellationToken) | 异步按 ID 获取日历。 |
| [FetchCalendarAsync](../../aspose.email.clients.google/igmailclientasync/fetchcalendarasync/)(string, CancellationToken) | 异步按 ID 获取扩展日历。 |
| [FetchExtCalendarAsync](../../aspose.email.clients.google/igmailclientasync/fetchextcalendarasync/)(string, CancellationToken) | 异步按 ID 获取扩展日历。 |
| [FetchMessageAsync](../../aspose.email.clients.google/igmailclientasync/fetchmessageasync/)(string, CancellationToken) | 异步按 ID 获取 Gmail 消息。 |
| [GetAllContactsAsync](../../aspose.email.clients.google/igmailclientasync/getallcontactsasync/)(CancellationToken) | 异步检索用户的所有联系人。 |
| [GetAllGroupsAsync](../../aspose.email.clients.google/igmailclientasync/getallgroupsasync/)(CancellationToken) | 异步检索用户的所有联系人组。 |
| [GetColorsAsync](../../aspose.email.clients.google/igmailclientasync/getcolorsasync/)(CancellationToken) | 异步检索用户的颜色信息。 |
| [GetContactAsync](../../aspose.email.clients.google/igmailclientasync/getcontactasync/#getcontactasync)(Contact, CancellationToken) | 异步通过对象检索联系人。 |
| [GetContactAsync](../../aspose.email.clients.google/igmailclientasync/getcontactasync/#getcontactasync_1)(string, CancellationToken) | 异步通过 URI 检索联系人。 |
| [GetContactsFromGroupAsync](../../aspose.email.clients.google/igmailclientasync/getcontactsfromgroupasync/#getcontactsfromgroupasync)(GoogleContactGroup, CancellationToken) | 异步从联系人组检索联系人。 |
| [GetContactsFromGroupAsync](../../aspose.email.clients.google/igmailclientasync/getcontactsfromgroupasync/#getcontactsfromgroupasync_1)(string, CancellationToken) | 异步通过组 ID 从联系人组检索联系人。 |
| [GetFilterAsync](../../aspose.email.clients.google/igmailclientasync/getfilterasync/)(string, CancellationToken) | 异步通过 ID 检索 Gmail 过滤器。 |
| [GetFreebusyInfoAsync](../../aspose.email.clients.google/igmailclientasync/getfreebusyinfoasync/)(FreebusyQuery, CancellationToken) | 异步检索指定查询的空闲/忙碌信息。 |
| [GetSettingAsync](../../aspose.email.clients.google/igmailclientasync/getsettingasync/)(string, CancellationToken) | 异步通过名称检索特定设置。 |
| [GetSettingsAsync](../../aspose.email.clients.google/igmailclientasync/getsettingsasync/)(CancellationToken) | 异步检索用户的所有设置。 |
| [ImportAppointmentAsync](../../aspose.email.clients.google/igmailclientasync/importappointmentasync/)(string, Appointment, CancellationToken) | 异步将约会导入指定的日历。 |
| [ListAccessRulesAsync](../../aspose.email.clients.google/igmailclientasync/listaccessrulesasync/)(string, CancellationToken) | 异步检索日历的所有访问控制规则。 |
| [ListAppointmentInstancesAsync](../../aspose.email.clients.google/igmailclientasync/listappointmentinstancesasync/)(string, string, CancellationToken) | 异步检索循环约会的所有实例。 |
| [ListAppointmentsAsync](../../aspose.email.clients.google/igmailclientasync/listappointmentsasync/)(string, CancellationToken) | 异步从指定的日历检索所有约会。 |
| [ListCalendarsAsync](../../aspose.email.clients.google/igmailclientasync/listcalendarsasync/#listcalendarsasync_1)(CancellationToken) | 异步检索用户的日历列表。 |
| [ListCalendarsAsync](../../aspose.email.clients.google/igmailclientasync/listcalendarsasync/#listcalendarsasync)(AccessRole, bool, CancellationToken) | 异步检索用户的日历列表。 |
| [ListFiltersAsync](../../aspose.email.clients.google/igmailclientasync/listfiltersasync/)(CancellationToken) | 异步检索 Gmail 过滤器列表。 |
| [ListMessagesAsync](../../aspose.email.clients.google/igmailclientasync/listmessagesasync/)(CancellationToken) | 异步检索 Gmail 消息列表。 |
| [MoveAppointmentAsync](../../aspose.email.clients.google/igmailclientasync/moveappointmentasync/#moveappointmentasync_1)(string, string, string, CancellationToken) | 异步将约会移动到另一个日历。 |
| [MoveAppointmentAsync](../../aspose.email.clients.google/igmailclientasync/moveappointmentasync/#moveappointmentasync)(string, string, string, bool, CancellationToken) | 异步将约会移动到另一个日历并带有通知选项。 |
| [SendMessageAsync](../../aspose.email.clients.google/igmailclientasync/sendmessageasync/)(MailMessage, CancellationToken) | 异步发送 Gmail 消息。 |
| [UpdateAccessRuleAsync](../../aspose.email.clients.google/igmailclientasync/updateaccessruleasync/)(string, AccessControlRule, CancellationToken) | 异步更新日历的访问控制规则。 |
| [UpdateAppointmentAsync](../../aspose.email.clients.google/igmailclientasync/updateappointmentasync/)(string, Appointment, CancellationToken) | 异步更新指定日历中的约会。 |
| [UpdateCalendarAsync](../../aspose.email.clients.google/igmailclientasync/updatecalendarasync/)(Calendar, CancellationToken) | 异步更新日历。 |
| [UpdateContactAsync](../../aspose.email.clients.google/igmailclientasync/updatecontactasync/)(Contact, CancellationToken) | 异步更新联系人。 |
| [UpdateContactPhotoAsync](../../aspose.email.clients.google/igmailclientasync/updatecontactphotoasync/)(ContactPhoto, CancellationToken) | 异步更新联系人照片。 |
| [UpdateExtCalendarAsync](../../aspose.email.clients.google/igmailclientasync/updateextcalendarasync/#updateextcalendarasync_1)(ExtendedCalendar, CancellationToken) | 异步更新扩展日历。 |
| [UpdateExtCalendarAsync](../../aspose.email.clients.google/igmailclientasync/updateextcalendarasync/#updateextcalendarasync)(ExtendedCalendar, bool, CancellationToken) | 异步更新带有颜色格式选项的扩展日历。 |

### 另请参见

* interface [IGmailClient](../igmailclient/)
* namespace [Aspose.Email.Clients.Google](../../aspose.email.clients.google/)
* assembly [Aspose.Email](../../)


