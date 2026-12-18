---
title: "Aspose::Email::Calendar::Appointment 类"
linktitle: "Appointment"
articleTitle: "Appointment"
second_title: "Aspose.Email for C++"
description: "表示电子邮件的日历。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.calendar/appointment/
---

## Appointment class

表示电子邮件的日历。

此示例演示如何向电子邮件消息添加日历。

```csharp
MailMessage msg = new MailMessage();
 
//事件的参与者
MailAddressCollection attendees = new MailAddressCollection();
attendees.Add(new MailAddress("person1@domain.com"));
attendees.Add(new MailAddress("person2@domain.com"));
attendees.Add(new MailAddress("person3@domain.com"));
 
//创建约会
Appointment app = new Appointment("Room 112",new DateTime(2006,7,17,13,0,0),new DateTime(2006,7,17,14,0,0),new MailAddress("somebody@domain.com"), attendees );
cal.Summary = "Release Meetting";
cal.Description = "Discuss for the next release";
 
//将日历添加到消息中
msg.AddAlternateView(app.RequestApointment());
 
//发送电子邮件消息
SmtpClient smtp= new SmtpClient("smtp.server.com", 25, "user", "password");
smtp.Send(msg);
```

```vb
Dim msg As MailMessage =  New MailMessage()
 
'attendees for the event
Dim attendees As MailAddressCollection =  New MailAddressCollection()
attendees.Add(New MailAddress("person1@domain.com"))
attendees.Add(New MailAddress("person2@domain.com"))
attendees.Add(New MailAddress("person3@domain.com"))
 
'create calendar
Dim cal As Appointment =  New Appointment("Room 112",New DateTime(2006,7,17,13,0,0),New DateTime(2006,7,17,14,0,0),New MailAddress("somebody@domain.com"),attendees)
cal.Summary = "Release Meetting"
cal.Description = "Discuss for the next release"
 
'add calendar to the message
msg.AddAlternateView(app.RequestApointment())
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Appointment (8 overloads)](./appointment/) | 初始化 Appointment 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [CancelAppointment (2 overloads)](./cancelappointment/) | 取消约会。 |
| [get_Action](./get_action/) | 获取约会操作 |
| [get_Attachments](./get_attachments/) | 获取约会的附件集合。 |
| [get_Attendees](./get_attendees/) | 获取与会者。 |
| [get_Class](./get_class/) | 指定约会的访问分类。 |
| [get_CreatedDate](./get_createddate/) | 获取创建日历信息的日期和时间。 |
| [get_DateTimeStamp](./get_datetimestamp/) | 获取 iCalendar 对象实例创建的日期/时间.. |
| [get_Description](./get_description/) | 获取描述。 |
| [get_EndDate](./get_enddate/) | 获取结束日期。 |
| [get_EndTimeZone](./get_endtimezone/) | 结束时区 |
| [get_EndTimeZoneInfo](./get_endtimezoneinfo/) | 结束时区 |
| [get_ExtendedProperties](./get_extendedproperties/) | 获取项目的扩展属性。 |
| [get_Flags](./get_flags/) | 获取约会标志。 |
| [get_HtmlDescription](./get_htmldescription/) | 获取描述的 html 表示形式。 |
| [get_Id](./get_id/) | 对象标识符 |
| [get_IsDescriptionHtml](./get_isdescriptionhtml/) | 获取指示描述是否为 HTML 格式的值 |
| [get_LastModifiedDate](./get_lastmodifieddate/) | 获取日历信息上次修订的日期和时间。 |
| [get_Location](./get_location/) | 获取位置。 |
| [get_MethodType](./get_methodtype/) | 获取与日历对象关联的 iCalendar 对象方法类型。 |
| [get_MicrosoftBusyStatus](./get_microsoftbusystatus/) | 指定约会的忙碌状态。 |
| [get_MicrosoftImportance](./get_microsoftimportance/) | 指定约会的重要性。 |
| [get_MicrosoftIntendedStatus](./get_microsoftintendedstatus/) | 指定约会的预期状态。 |
| [get_OptionalAttendees](./get_optionalattendees/) | 获取可选与会者。 |
| [get_Organizer](./get_organizer/) | 获取组织者。 |
| [get_Recurrence](./get_recurrence/) | 获取重复模式。 |
| [get_Reminders](./get_reminders/) | 包含 AppointmentReminder 对象的集合。 |
| [get_SequenceId](./get_sequenceid/) | 获取序列 ID。 |
| [get_StartDate](./get_startdate/) | 获取开始日期。 |
| [get_StartTimeZone](./get_starttimezone/) | 开始时区 |
| [get_StartTimeZoneInfo](./get_starttimezoneinfo/) | 开始时区 |
| [get_Status](./get_status/) | 获取对象的整体状态或确认。 |
| [get_Summary](./get_summary/) | 获取摘要。 |
| [get_Transparency](./get_transparency/) | 指定此约会是否应在可用性搜索中可见。 |
| [get_UniqueId](./get_uniqueid/) | 获取包含日历项 GUID 的字符串值。在 MS Exchange 中，这对应于 PidLidGlobalObjectId mapi 属性。 |
| [get_Version](./get_version/) | 获取 ICS/VCS 文件的版本。 |
| [GetAppointmentHtml](./getappointmenthtml/) | 获取日历 HTML。 |
| [GetAppointmentText (2 overloads)](./getappointmenttext/) | 获取日历文本。 |
| [GetMediaTypeValue](./getmediatypevalue/) |  |
| [Load (5 overloads)](./load/) | 从流中加载约会 |
| [RequestApointment (3 overloads)](./requestapointment/) | 请求约会。 |
| [ResetTimeZone](./resettimezone/) | 设置本地时区 |
| [Save (6 overloads)](./save/) | 使用默认保存选项将约会以 iCalendar 格式保存到文件 |
| [set_Action](./set_action/) | 设置约会操作 |
| [set_Attendees](./set_attendees/) | 设置与会者。 |
| [set_Class](./set_class/) | 指定约会的访问分类。 |
| [set_CreatedDate](./set_createddate/) | 设置日历信息创建的日期和时间。 |
| [set_DateTimeStamp](./set_datetimestamp/) | 设置 iCalendar 对象实例创建的日期/时间.. |
| [set_Description](./set_description/) | 设置描述。 |
| [set_EndDate](./set_enddate/) | 设置结束日期。 |
| [set_EndTimeZone](./set_endtimezone/) | 结束时区 |
| [set_EndTimeZoneInfo](./set_endtimezoneinfo/) | 结束时区 |
| [set_Flags](./set_flags/) | 设置约会标志。 |
| [set_HtmlDescription](./set_htmldescription/) | 设置描述的 HTML 表示形式。 |
| [set_IsDescriptionHtml](./set_isdescriptionhtml/) | 设置指示描述是否为 HTML 格式的值 |
| [set_LastModifiedDate](./set_lastmodifieddate/) | 设置日历信息上次修订的日期和时间。 |
| [set_Location](./set_location/) | 设置位置。 |
| [set_MethodType](./set_methodtype/) | 设置与日历对象关联的 iCalendar 对象方法类型。 |
| [set_MicrosoftBusyStatus](./set_microsoftbusystatus/) | 指定约会的忙碌状态。 |
| [set_MicrosoftImportance](./set_microsoftimportance/) | 指定约会的重要性。 |
| [set_MicrosoftIntendedStatus](./set_microsoftintendedstatus/) | 指定约会的预期状态。 |
| [set_Organizer](./set_organizer/) | 设置组织者。 |
| [set_Recurrence](./set_recurrence/) | 设置重复模式。 |
| [set_SequenceId](./set_sequenceid/) | 获取序列 ID。 |
| [set_StartDate](./set_startdate/) | 设置开始日期。 |
| [set_StartTimeZone](./set_starttimezone/) | 开始时区 |
| [set_StartTimeZoneInfo](./set_starttimezoneinfo/) | 开始时区 |
| [set_Status](./set_status/) | 设置对象的整体状态或确认。 |
| [set_Summary](./set_summary/) | 设置摘要。 |
| [set_Transparency](./set_transparency/) | 指定此约会是否应在可用性搜索中可见。 |
| [set_UniqueId](./set_uniqueid/) | 设置包含日历项 GUID 的字符串值。在 MS Exchange 中，这对应于 PidLidGlobalObjectId MAPI 属性。 |
| [set_Version](./set_version/) | 获取 ICS/VCS 文件的版本。 |
| [SetTimeZone](./settimezone/) | 设置时区 |
| [ToMailMessage (3 overloads)](./tomailmessage/) | 将 ICalendar 项目 (.ics) 转换为 MIME (.eml) 消息。 |
| [ToMapiMessage](./tomapimessage/) | 将 ICalendar 项目 (.ics) 转换为 MAPI (.msg) 消息。 |
| [UpdateAppointment (2 overloads)](./updateappointment/) | 更新约会。 |
| [Aspose::Email::Clients::Google::Commands::CalendarAPI::V3::Parsers::AppointmentReader](./asposeemailclientsgooglecommandscalendarapiv3parsersappointmentreader/) |  |
| [Aspose::Email::Clients::Google::Commands::CalendarAPI::V3::Parsers::AppointmentWriter](./asposeemailclientsgooglecommandscalendarapiv3parsersappointmentwriter/) |  |
| [Aspose::Email::Storage::Zimbra::ZimbraCalendar](./asposeemailstoragezimbrazimbracalendar/) |  |
| [Aspose::Email::Tools::CalendarConverter](./asposeemailtoolscalendarconverter/) |  |
| [CalendarWriter](./calendarwriter/) |  |
| [categories](./categories/) |  |
| [exDates](./exdates/) |  |
| [extendedProperties](./extendedproperties/) |  |
| [isLoaded](./isloaded/) |  |
| [optionalAttendees](./optionalattendees/) |  |
| [recurrenceSpecialCases](./recurrencespecialcases/) |  |
| [sequence](./sequence/) |  |
| [sequenceId](./sequenceid/) |  |

