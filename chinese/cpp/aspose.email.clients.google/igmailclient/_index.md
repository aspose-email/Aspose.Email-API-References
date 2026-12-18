---
title: "Aspose::Email::Clients::Google::IGmailClient 类"
linktitle: "IGmailClient"
articleTitle: "IGmailClient"
second_title: "Aspose.Email for C++"
description: "表示 Gmail 客户端的接口"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.google/igmailclient/
---

## IGmailClient class

**Inherits:** Aspose::Email::Clients::Google::IBaseGmailClient

表示 Gmail 客户端的接口

## 方法

| 名称 | 描述 |
| --- | --- |
| [AppendMessage (2 overloads)](./appendmessage/) | 直接将消息追加到 INBOX，类似于 IMAP APPEND，绕过大多数扫描和分类。不会发送消息。 |
| [ClearCalendar](./clearcalendar/) | 清除日历。 |
| [CreateAccessRule](./createaccessrule/) | 创建访问规则 |
| [CreateAppointment](./createappointment/) | 创建约会。 |
| [CreateCalendar (2 overloads)](./createcalendar/) | 创建日历。 |
| [CreateContact (2 overloads)](./createcontact/) | 为指定的电子邮件创建联系人 |
| [CreateContactPhoto](./createcontactphoto/) | 创建联系人照片 |
| [CreateFilter](./createfilter/) | 创建过滤器。 |
| [DeleteAccessRule](./deleteaccessrule/) | 删除访问规则 |
| [DeleteAppointment](./deleteappointment/) | 删除约会。 |
| [DeleteCalendar](./deletecalendar/) | 删除日历。 |
| [DeleteContact](./deletecontact/) | 删除指定的联系人 |
| [DeleteContactPhoto](./deletecontactphoto/) | 删除联系人照片 |
| [DeleteFilter](./deletefilter/) | 立即且永久删除指定的过滤器。 |
| [DeleteMessage (2 overloads)](./deletemessage/) | 立即且永久删除指定的消息。此操作无法撤销。建议使用带参数 moveToTrash 的 DeleteMessage 方法进行覆盖。 |
| [FetchAccessRule](./fetchaccessrule/) | 获取访问规则 |
| [FetchAppointment](./fetchappointment/) | 通过标识符获取约会。 |
| [FetchCalendar](./fetchcalendar/) | 通过标识符获取日历。 |
| [FetchMessage](./fetchmessage/) | 获取指定的消息。 |
| [GetAllContacts](./getallcontacts/) | 获取所有联系人。 |
| [GetAllGroups](./getallgroups/) | 获取所有联系人组。 |
| [GetColors](./getcolors/) | 获取颜色信息 |
| [GetContact (2 overloads)](./getcontact/) | 参数 contact Contact 用于刷新 返回 Contact 对象，表示 Gmail 的联系人 异常 当操作失败时抛出 WebException |
| [GetContactsFromGroup](./getcontactsfromgroup/) | 获取属于指定组的联系人。 |
| [GetFilter](./getfilter/) | 获取过滤器。 |
| [GetFreebusyInfo](./getfreebusyinfo/) | 获取空闲/忙碌信息 |
| [GetPhoto (2 overloads)](./getphoto/) | 获取联系人照片 |
| [GetSetting](./getsetting/) | 按名称获取设置 |
| [GetSettings](./getsettings/) | 获取设置字典 |
| [ImportAppointment](./importappointment/) | 将约会导入日历 |
| [ListAccessRules](./listaccessrules/) | 获取访问规则列表 |
| [ListAppointmentInstances](./listappointmentinstances/) | 获取日历的约会实例列表。 |
| [ListAppointments](./listappointments/) | 获取日历的约会列表。 |
| [ListCalendars (2 overloads)](./listcalendars/) | 获取日历数组。 |
| [ListFilters](./listfilters/) | 列出 Gmail 用户的消息过滤器。 |
| [ListMessages](./listmessages/) | 列出用户邮箱中的消息。 |
| [MoveAppointment (2 overloads)](./moveappointment/) | 将约会移动到另一个日历。 |
| [SendMessage](./sendmessage/) | 将指定的消息发送给 To、Cc 和 Bcc 头部中的收件人。 |
| [UpdateAccessRule](./updateaccessrule/) | 更新访问规则 |
| [UpdateAppointment](./updateappointment/) | 更新约会。 |
| [UpdateCalendar (2 overloads)](./updatecalendar/) | 更新日历 |
| [UpdateContact](./updatecontact/) | 更新联系人 |
| [UpdateContactPhoto](./updatecontactphoto/) | 创建或更新联系人照片 |

