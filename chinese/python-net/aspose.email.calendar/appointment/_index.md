---
title: "Appointment"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 10
url: /zh/python-net/aspose.email.calendar/appointment/
---

## Appointment class

表示电子邮件的日历。

Appointment 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| Appointment(location, start_date, end_date, organizer, attendees) | 初始化 Appointment 类的新实例 |
| Appointment(location, summary, description, start_date, end_date, organizer, attendees) | 初始化 Appointment 类的新实例 |
| Appointment(location, summary, description, start_date, end_date, organizer, attendees, uid) | 初始化 Appointment 类的新实例 |
| Appointment(location, summary, description, start_date, end_date, organizer, attendees, recurrence_pattern) | 初始化 Appointment 类的新实例 |
| Appointment(location, summary, description, start_date, end_date, organizer, attendees, uid, recurrence_pattern) | 初始化 Appointment 类的新实例 |
## 属性
| 名称 | 描述 |
| :- | :- |
| 位置 | 获取或设置位置。 |
| microsoft_importance | 指定约会的重要性。 |
| microsoft_busy_status | 指定约会的 BUSY 状态。 |
| microsoft_intended_status | 指定约会的 INTENDED 状态。 |
| 透明度 | 指定此约会是否应在可用性搜索中可见。 |
| status | 获取或设置对象的整体状态或确认。 |
| summary | 获取或设置摘要。 |
| description | 获取或设置描述。 |
| html_description | 获取或设置描述的 HTML 表示。 |
| is_description_html | 获取或设置指示描述是否为 HTML 格式的值 |
| start_date | 获取或设置开始日期。 |
| 结束日期 | 获取或设置结束日期。 |
| date_time_stamp | 获取或设置 iCalendar 对象实例创建的日期/时间。 |
| 创建日期 | 获取或设置日历信息创建的日期和时间。 |
| 最后修改日期 | 获取或设置日历信息上次修订的日期和时间。 |
| attendees | 获取或设置与会者。 |
| optional_attendees | 获取可选与会者。 |
| organizer | 获取或设置组织者。 |
| recurrence | 获取或设置重复模式。 |
| sequence_id | 获取序列 ID。 |
| version | 获取 ICS/VCS 文件的版本。 |
| flags | 获取或设置约会标志。 |
| method_type | 获取或设置与日历对象关联的 iCalendar 对象方法类型 <br/>            。 |
| reminders | 包含 AppointmentReminder [AppointmentReminder](/email/python-net/aspose.email.calendar/appointmentreminder/) 对象的集合。 |
| attachments | 获取约会的附件集合。 |
| start_time_zone | 开始时区 |
| end_time_zone | 结束时区 |
| unique_id | 获取或设置包含日历项 GUID 的字符串值。<br/>            在 MS Exchange 中，这对应于 PidLidGlobalObjectId MAPI 属性。 |
## 方法
| 名称 | 描述 |
| :- | :- |
| request_apointment() |  |
| request_apointment(seq_id) |  |
| cancel_appointment() |  |
| cancel_appointment(seq_id) |  |
| update_appointment() |  |
| update_appointment(seq_id) |  |
| to_mail_message(action, seq_id) |  |
| to_mail_message(action) |  |
| to_mail_message() |  |
| get_appointment_text() |  |
| get_appointment_text(formatting_options) |  |
| save(file_path) |  |
| save(file_path, save_format) |  |
| save(file_path, save_options) |  |
| save(stream) |  |
| save(stream, save_format) |  |
| save(stream, save_options) |  |
| load(file_path) | 从文件加载 [Appointment](/email/python-net/aspose.email.calendar/appointment/)。<br/>支持的文件格式：iCalendar |
| load(file_path, options) | 从文件加载 [Appointment](/email/python-net/aspose.email.calendar/appointment/)。<br/>支持的文件格式：iCalendar |
| load(stream) | 从文件加载 [Appointment](/email/python-net/aspose.email.calendar/appointment/)。<br/>支持的文件格式：iCalendar |
| load(stream, apply_local_time_zone) | 从文件加载 [Appointment](/email/python-net/aspose.email.calendar/appointment/)。<br/>支持的文件格式：iCalendar |
| load(stream, options) | 从文件加载 [Appointment](/email/python-net/aspose.email.calendar/appointment/)。<br/>支持的文件格式：iCalendar |
| reset_time_zone() |  |
| set_time_zone(tz_name) |  |
| to_mapi_message() |  |
| get_appointment_html() |  |

### 另请参阅

* namespace [aspose.email.calendar](/email/python-net/aspose.email.calendar/)
* assembly [Aspose.Email](/email/python-net/)

