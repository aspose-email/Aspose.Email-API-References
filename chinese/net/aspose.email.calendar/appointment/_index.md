---
title: "Appointment 类"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.Appointment 类。表示日历事件，例如可以从 iCalendar ICS 或 Outlook MSG 读取并保存，或通过电子邮件作为会议请求发送的会议或约会。"
type: docs
weight: 410
url: /zh/net/aspose.email.calendar/appointment/
---
## Appointment class

表示日历事件，例如会议或约会，可从 iCalendar（ICS）或 Outlook MSG 读取并保存，或通过电子邮件发送为会议请求。

```csharp
public class Appointment
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Appointment](appointment/#constructor)(string, DateTime, DateTime, MailAddress, MailAddressCollection) | 使用事件的位置、时间、组织者和与会者初始化 `Appointment` 类的新实例。 |
| [Appointment](appointment/#constructor_1)(string, string, string, DateTime, DateTime, MailAddress, MailAddressCollection) | 使用事件的位置、摘要、描述、时间、组织者和与会者初始化 `Appointment` 类的新实例。 |
| [Appointment](appointment/#constructor_2)(string, string, string, DateTime, DateTime, MailAddress, MailAddressCollection, RecurrencePattern) | 为循环事件初始化 `Appointment` 类的新实例。 |
| [Appointment](appointment/#constructor_3)(string, string, string, DateTime, DateTime, MailAddress, MailAddressCollection, string) | 使用显式唯一标识符初始化 `Appointment` 类的新实例。 |
| [Appointment](appointment/#constructor_4)(string, string, string, DateTime, DateTime, MailAddress, MailAddressCollection, string, RecurrencePattern) | 为具有显式唯一标识符的循环事件初始化 `Appointment` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Attachments](../../aspose.email.calendar/appointment/attachments/) { get; } | 获取附加到事件的文件。 |
| [Attendees](../../aspose.email.calendar/appointment/attendees/) { get; set; } | 获取或设置事件的与会者，除去可选的与会者，它们位于 `OptionalAttendees` 中。 |
| [Class](../../aspose.email.calendar/appointment/class/) { get; set; } | 获取或设置事件的访问分类（iCalendar CLASS 属性）。 |
| [CreatedDate](../../aspose.email.calendar/appointment/createddate/) { get; set; } | 获取或设置事件创建的日期和时间（iCalendar CREATED 属性）。 |
| [DateTimeStamp](../../aspose.email.calendar/appointment/datetimestamp/) { get; set; } | 获取或设置 iCalendar 对象创建的日期和时间（iCalendar DTSTAMP 属性）。 |
| [Description](../../aspose.email.calendar/appointment/description/) { get; set; } | 获取或设置事件的纯文本描述。 |
| [EndDate](../../aspose.email.calendar/appointment/enddate/) { get; set; } | 获取或设置事件的结束日期和时间。 |
| [EndTimeZone](../../aspose.email.calendar/appointment/endtimezone/) { get; set; } | 获取或设置事件结束时的时区。 |
| [Flags](../../aspose.email.calendar/appointment/flags/) { get; set; } | 获取或设置事件的标志，例如它是否持续整天。 |
| [HtmlDescription](../../aspose.email.calendar/appointment/htmldescription/) { get; set; } | 获取或设置描述的 HTML 版本。 |
| [LastModifiedDate](../../aspose.email.calendar/appointment/lastmodifieddate/) { get; set; } | 获取或设置事件最后修改的日期和时间（iCalendar LAST-MODIFIED 属性）。 |
| [Location](../../aspose.email.calendar/appointment/location/) { get; set; } | 获取或设置事件的位置。 |
| [MethodType](../../aspose.email.calendar/appointment/methodtype/) { get; set; } | 获取或设置事件的 iCalendar METHOD，例如请求或取消。新约会的默认值是 `AppointmentMethodType.Request`。 |
| [MicrosoftBusyStatus](../../aspose.email.calendar/appointment/microsoftbusystatus/) { get; set; } | 获取或设置组织者日历中事件时间的显示方式，例如忙碌或空闲（X-MICROSOFT-CDO-BUSYSTATUS 属性）。 |
| [MicrosoftImportance](../../aspose.email.calendar/appointment/microsoftimportance/) { get; set; } | 获取或设置事件的重要性（X-MICROSOFT-CDO-IMPORTANCE 属性）。 |
| [MicrosoftIntendedStatus](../../aspose.email.calendar/appointment/microsoftintendedstatus/) { get; set; } | 获取或设置组织者希望与会者显示会议时间的方式，例如忙碌或空闲（X-MICROSOFT-CDO-INTENDEDSTATUS 属性）。 |
| [MSProperties](../../aspose.email.calendar/appointment/msproperties/) { get; } | 获取事件的 Microsoft 特定属性（名称以 X-MICROSOFT 开头的属性），以属性名称为键。 |
| [OptionalAttendees](../../aspose.email.calendar/appointment/optionalattendees/) { get; } | 获取事件的可选与会者（ROLE=OPT-PARTICIPANT 的与会者）。 |
| [Organizer](../../aspose.email.calendar/appointment/organizer/) { get; set; } | 获取或设置事件的组织者。 |
| [ProductId](../../aspose.email.calendar/appointment/productid/) { get; set; } | 获取或设置创建事件的产品标识符（iCalendar 的 PRODID 属性）。 |
| [Recurrence](../../aspose.email.calendar/appointment/recurrence/) { get; set; } | 获取或设置事件的重复模式，如果不重复则为 `null`。 |
| [Reminders](../../aspose.email.calendar/appointment/reminders/) { get; } | 获取事件的提醒（闹钟）。 |
| [SequenceId](../../aspose.email.calendar/appointment/sequenceid/) { get; } | 获取事件的修订序列号（iCalendar 的 SEQUENCE 属性），从源读取。 |
| [StartDate](../../aspose.email.calendar/appointment/startdate/) { get; set; } | 获取或设置事件的开始日期和时间。 |
| [StartTimeZone](../../aspose.email.calendar/appointment/starttimezone/) { get; set; } | 获取或设置事件开始的时区。 |
| [Status](../../aspose.email.calendar/appointment/status/) { get; set; } | 获取或设置事件的状态，例如暂定或已确认（iCalendar 的 STATUS 属性）。新预约的默认值是 `AppointmentStatus.Tentative`。 |
| [Summary](../../aspose.email.calendar/appointment/summary/) { get; set; } | 获取或设置事件的摘要（主题）。 |
| [Transparency](../../aspose.email.calendar/appointment/transparency/) { get; set; } | 获取或设置事件在空闲/忙碌查询中是否阻塞时间（iCalendar 的 TRANSP 属性）。新预约的默认值是 `AppointmentTransparency.Opaque`。 |
| [UniqueId](../../aspose.email.calendar/appointment/uniqueid/) { get; set; } | 获取或设置事件的唯一标识符（iCalendar 的 UID 属性）。在 Microsoft Exchange 中，它对应于 PidLidGlobalObjectId MAPI 属性。 |
| [Version](../../aspose.email.calendar/appointment/version/) { get; } | 获取读取事件的日历版本：iCalendar (ICS) 为 2.0，vCalendar (VCS) 为 1.0。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [Load](../../aspose.email.calendar/appointment/load/#load)(Stream) | 从 iCalendar (ICS) 数据流加载约会。 |
| static [Load](../../aspose.email.calendar/appointment/load/#load_3)(string) | 从 iCalendar (ICS) 文件加载约会。 |
| static [Load](../../aspose.email.calendar/appointment/load/#load_1)(Stream, AppointmentLoadOptions) | 使用指定的选项从 iCalendar (ICS) 数据流加载约会。 |
| static [Load](../../aspose.email.calendar/appointment/load/#load_2)(Stream, bool) | 从 iCalendar (ICS) 数据流加载约会，可选择将其时间转换为本地时区。 |
| static [Load](../../aspose.email.calendar/appointment/load/#load_4)(string, AppointmentLoadOptions) | 使用指定的选项从 iCalendar (ICS) 文件加载约会。 |
| [CancelAppointment](../../aspose.email.calendar/appointment/cancelappointment/#cancelappointment)() | 创建此会议的取消（iCalendar METHOD:CANCEL），以发送给与会者。 |
| [CancelAppointment](../../aspose.email.calendar/appointment/cancelappointment/#cancelappointment_1)(int) | 创建此会议的取消（iCalendar METHOD:CANCEL），并使用指定的序列号。 |
| [GetAppointmentHtml](../../aspose.email.calendar/appointment/getappointmenthtml/)() | 以 HTML 形式返回约会的详细信息。 |
| [GetAppointmentText](../../aspose.email.calendar/appointment/getappointmenttext/#getappointmenttext)() | 以纯文本形式返回约会的详细信息。 |
| [GetAppointmentText](../../aspose.email.calendar/appointment/getappointmenttext/#getappointmenttext_1)(AppointmentFormattingOptions) | 返回约会的详细信息，使用指定的模板进行格式化。 |
| [RequestApointment](../../aspose.email.calendar/appointment/requestapointment/#requestapointment)() | 为此约会创建会议请求，METHOD 在 `MethodType` 中设置，序列号为 0。 |
| [RequestApointment](../../aspose.email.calendar/appointment/requestapointment/#requestapointment_1)(AppointmentMethodType) | 为此预约创建带有指定 iCalendar METHOD 的会议请求。 |
| [RequestApointment](../../aspose.email.calendar/appointment/requestapointment/#requestapointment_2)(int) | 为此预约创建带有指定序列号的会议请求。 |
| [ResetTimeZone](../../aspose.email.calendar/appointment/resettimezone/)() | 将事件的开始和结束时区设置为计算机的本地时区。 |
| [Save](../../aspose.email.calendar/appointment/save/#save)(Stream) | 以 iCalendar (ICS) 格式将预约保存到流中。 |
| [Save](../../aspose.email.calendar/appointment/save/#save_3)(string) | 将预约保存为 iCalendar (ICS) 文件。 |
| [Save](../../aspose.email.calendar/appointment/save/#save_1)(Stream, AppointmentSaveFormat) | 以指定格式（使用默认选项）将预约保存到流中。 |
| [Save](../../aspose.email.calendar/appointment/save/#save_2)(Stream, AppointmentSaveOptions) | 使用指定选项将预约保存到流中。 |
| [Save](../../aspose.email.calendar/appointment/save/#save_4)(string, AppointmentSaveFormat) | 以指定格式（使用默认选项）将预约保存到文件中。 |
| [Save](../../aspose.email.calendar/appointment/save/#save_5)(string, AppointmentSaveOptions) | 使用指定选项将预约保存到文件中。 |
| [SetTimeZone](../../aspose.email.calendar/appointment/settimezone/)(string) | 同时设置事件的开始和结束时区。 |
| [ToMailMessage](../../aspose.email.calendar/appointment/tomailmessage/#tomailmessage)() | 创建一封将此预约作为会议请求的电子邮件。 |
| [ToMailMessage](../../aspose.email.calendar/appointment/tomailmessage/#tomailmessage_1)(AppointmentAction) | 创建一封将此预约作为会议请求、更新或取消的电子邮件。 |
| [ToMailMessage](../../aspose.email.calendar/appointment/tomailmessage/#tomailmessage_2)(AppointmentAction, int) | 创建一封将此预约作为会议请求、更新或取消的电子邮件。 |
| [ToMapiMessage](../../aspose.email.calendar/appointment/tomapimessage/)() | 将预约转换为 Outlook 消息，随后可保存为 .msg 文件。 |
| [UpdateAppointment](../../aspose.email.calendar/appointment/updateappointment/#updateappointment)() | 创建此会议的更新以发送给与会者。 |
| [UpdateAppointment](../../aspose.email.calendar/appointment/updateappointment/#updateappointment_1)(int) | 使用指定的序列号创建此会议的更新。 |

## 备注

使用 [`Load`](./load/) 从 .ics 文件或流中读取事件，并使用 [`Save`](./save/) 将其写入。要发送会议请求， 将 [`RequestApointment`](./requestapointment/) 返回的视图添加到 [`MailMessage`](../../aspose.email/mailmessage/) 中，或调用 [`ToMailMessage`](./tomailmessage/)。

会议的整个生命周期由三种方法覆盖：[`RequestApointment`](./requestapointment/) 邀请与会者，[`UpdateAppointment`](./updateappointment/) 通知他们变更，[`CancelAppointment`](./cancelappointment/) 取消会议。它们每次都会递增序列号，以便收件人区分不同的修订。

一个日历可能包含多个事件。[`Load`](./load/) 只返回第一个，因此使用 [`CalendarReader`](../calendarreader/) 读取全部事件，并使用 [`CalendarWriter`](../calendarwriter/) 将多个事件写入单个文件。

设置 [`Recurrence`](./recurrence/) 将事件转换为重复系列，并向 [`Reminders`](./reminders/) 添加 [`AppointmentReminder`](../appointmentreminder/) 对象，以便日历应用在事件开始前提醒用户。

## 示例

本示例演示如何向电子邮件添加日历。

[C#]

```csharp
MailMessage msg = new MailMessage();

//事件的与会者
MailAddressCollection attendees = new MailAddressCollection();
attendees.Add(new MailAddress("person1@domain.com"));
attendees.Add(new MailAddress("person2@domain.com"));
attendees.Add(new MailAddress("person3@domain.com"));

//创建预约
Appointment app = new Appointment("Room 112",new DateTime(2006,7,17,13,0,0),new DateTime(2006,7,17,14,0,0),new MailAddress("somebody@domain.com"), attendees );
app.Summary = "Release Meeting";
app.Description = "Discuss for the next release";

//向消息添加日历
msg.AddAlternateView(app.RequestApointment());

//发送电子邮件
SmtpClient smtp= new SmtpClient("smtp.server.com", 25, "user", "password");
smtp.Send(msg);
```

[Visual Basic]

```csharp
Dim msg As MailMessage =  New MailMessage() 

'attendees for the event
Dim attendees As MailAddressCollection =  New MailAddressCollection() 
attendees.Add(New MailAddress("person1@domain.com"))
attendees.Add(New MailAddress("person2@domain.com"))
attendees.Add(New MailAddress("person3@domain.com"))

'create appointment
Dim app As Appointment =  New Appointment("Room 112",New DateTime(2006,7,17,13,0,0),New DateTime(2006,7,17,14,0,0),New MailAddress("somebody@domain.com"),attendees) 
app.Summary = "Release Meeting"
app.Description = "Discuss for the next release"

'add calendar to the message
msg.AddAlternateView(app.RequestApointment())
```

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


