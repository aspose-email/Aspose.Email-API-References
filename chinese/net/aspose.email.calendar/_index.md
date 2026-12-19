---
title: "Aspose.Email.Calendar"
second_title: "Aspose.Email 的 .NET API 参考"
description: "创建、读取和保存 iCalendar（ICS）和 Outlook（MSG）格式的约会、任务和提醒，并将它们转换为电子邮件会议请求。"
type: docs
weight: 50
url: /zh/net/aspose.email.calendar/
---
创建、读取和保存 iCalendar（ICS）和 Outlook MSG 格式的约会、任务和提醒，并将它们转换为电子邮件会议请求。

## 类

| 类 | 描述 |
| --- | --- |
| [Appointment](./appointment/) | 表示日历事件，例如会议或约会，可从 iCalendar（ICS）或 Outlook MSG 读取并保存，或通过电子邮件发送为会议请求。 |
| [AppointmentCollection](./appointmentcollection/) | 一个由 [`Appointment`](../aspose.email.calendar/appointment/) 对象组成的集合，可作为单个单元进行操作。 |
| [AppointmentFormattingOptions](./appointmentformattingoptions/) | 由 [`GetAppointmentText`](../aspose.email.calendar/appointment/getappointmenttext/) 使用的模板，用于将约会详情呈现为纯文本或 HTML。 |
| [AppointmentIcsSaveOptions](./appointmenticssaveoptions/) | 表示将约会或会议保存为 ICS（iCalendar）文件的选项。 |
| [AppointmentLoadOptions](./appointmentloadoptions/) | 表示从 ICS（iCalendar）文件加载约会的选项。 |
| [AppointmentMsgSaveOptions](./appointmentmsgsaveoptions/) | 表示将约会或会议保存为 Outlook 消息（MSG）文件的选项。 |
| [AppointmentReminder](./appointmentreminder/) | 表示事件的提醒（iCalendar VALARM 组件）。 |
| [AppointmentReminderCollection](./appointmentremindercollection/) | 一个由 [`AppointmentReminder`](../aspose.email.calendar/appointmentreminder/) 对象组成的集合，表示约会的提醒。 |
| [AppointmentSaveOptions](./appointmentsaveoptions/) | 约会保存选项的基类；使用 [`AppointmentIcsSaveOptions`](../aspose.email.calendar/appointmenticssaveoptions/) 或 [`AppointmentMsgSaveOptions`](../aspose.email.calendar/appointmentmsgsaveoptions/)。 |
| [CalendarReader](./calendarreader/) | 逐个读取 iCalendar（ICS）文件或流中的事件。 |
| [CalendarWriter](./calendarwriter/) | 将事件逐个写入 iCalendar（ICS）文件或流。 |
| [ReminderAttachment](./reminderattachment/) | 表示附加到提醒的文件，例如音频提醒的声音，可作为内联数据或 URI 提供。 |
| [ReminderAttachmentCollection](./reminderattachmentcollection/) | 表示附加到提醒的 [`ReminderAttachment`](../aspose.email.calendar/reminderattachment/) 对象列表。 |
| [ReminderAttendee](./reminderattendee/) | 表示电子邮件提醒的收件人。 |
| [ReminderAttendeeCollection](./reminderattendeecollection/) | 表示由提醒通知的 [`ReminderAttendee`](../aspose.email.calendar/reminderattendee/) 对象列表。 |
| [ReminderDuration](./reminderduration/) | 表示提醒触发器使用的时间长度或重复间隔。 |
| [ReminderTrigger](./remindertrigger/) | 定义提醒何时触发：在绝对日期和时间，或相对于事件开始或结束的时间。 |
| [Task](./task/) | 表示任务（iCalendar VTODO 组件），可从 iCalendar 读取并保存到 iCalendar 或 Outlook MSG。 |
| [TaskCollection](./taskcollection/) | 一个可作为单元操作的 [`Task`](../aspose.email.calendar/task/) 对象集合。 |
| [TaskIcsSaveOptions](./taskicssaveoptions/) | 将任务保存为 iCalendar（ICS）格式的选项。 |
| [TaskMsgSaveOptions](./taskmsgsaveoptions/) | 将任务保存为 Outlook 消息（MSG）的选项。 |
| [TaskSaveOptions](./tasksaveoptions/) | 任务保存选项的基类；使用 [`TaskIcsSaveOptions`](../aspose.email.calendar/taskicssaveoptions/) 或 [`TaskMsgSaveOptions`](../aspose.email.calendar/taskmsgsaveoptions/)。 |
## 枚举

| 枚举 | 描述 |
| --- | --- |
| [AppointmentAction](./appointmentaction/) | 指定日历消息是创建、更新还是取消事件。 |
| [AppointmentClass](./appointmentclass/) | 定义事件的访问分类（iCalendar CLASS 属性）。 |
| [AppointmentFlags](./appointmentflags/) | 描述约会特殊特征的标志。 |
| [AppointmentMethodType](./appointmentmethodtype/) | 定义日历对象的 iCalendar METHOD，依据 iTIP（RFC 5546）规定。 |
| [AppointmentSaveFormat](./appointmentsaveformat/) | 指定约会可以保存的格式。 |
| [AppointmentStatus](./appointmentstatus/) | 定义事件的整体确认状态（iCalendar STATUS 属性）。 |
| [AppointmentTransparency](./appointmenttransparency/) | 定义事件在空闲/忙碌搜索中是否阻塞时间（iCalendar TRANSP 属性）。 |
| [MSBusyStatus](./msbusystatus/) | 定义事件时间在日历中的显示方式，供 Microsoft Outlook 和 Exchange 使用（X-MICROSOFT-CDO-BUSYSTATUS 属性）。 |
| [MSImportance](./msimportance/) | 定义事件的重要性，供 Microsoft Outlook 和 Exchange 使用（X-MICROSOFT-CDO-IMPORTANCE 属性）。 |
| [MSIntendedStatus](./msintendedstatus/) | 定义组织者希望与会者显示会议时间的方式，供 Microsoft Outlook 和 Exchange 使用（X-MICROSOFT-CDO-INTENDEDSTATUS 属性）。 |
| [ReminderAction](./reminderaction/) | 定义提醒触发时的行为（iCalendar ACTION 属性）。 |
| [ReminderRelated](./reminderrelated/) | 定义相对提醒触发是从事件开始还是结束计量。 |
| [TaskStatus](./taskstatus/) | 定义任务工作进度的程度。 |
| [TIPMethod](./tipmethod/) | 定义与对象关联的 iTIP（iCalendar Transport-Independent Interoperability Protocol）方法。 |


