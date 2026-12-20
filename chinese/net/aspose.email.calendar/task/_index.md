---
title: "类 Task"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.Task 类。表示一个任务，即 iCalendar VTODO 组件，可从 iCalendar 读取并保存到 iCalendar 或 Outlook MSG。"
type: docs
weight: 880
url: /zh/net/aspose.email.calendar/task/
---
## Task class

表示任务（iCalendar VTODO 组件），可从 iCalendar 读取并保存到 iCalendar 或 Outlook MSG。

```csharp
public class Task : IDisposable
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Task](task/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Attachments](../../aspose.email.calendar/task/attachments/) { get; set; } | 获取或设置附加到任务的文件。 |
| [Attendees](../../aspose.email.calendar/task/attendees/) { get; set; } | 获取或设置任务的与会者（受让人）。 |
| [Body](../../aspose.email.calendar/task/body/) { get; set; } | 获取或设置任务的纯文本正文。 |
| [DueDate](../../aspose.email.calendar/task/duedate/) { get; set; } | 获取或设置用户期望任务工作完成的日期。 |
| [HtmlBody](../../aspose.email.calendar/task/htmlbody/) { get; set; } | 获取或设置任务的 HTML 正文。 |
| [Location](../../aspose.email.calendar/task/location/) { get; set; } | 获取或设置任务的位置。 |
| [Method](../../aspose.email.calendar/task/method/) { get; set; } | 获取或设置任务的 iTIP 方法，例如请求或发布。 |
| [Organizer](../../aspose.email.calendar/task/organizer/) { get; set; } | 获取或设置任务的组织者。 |
| [PercentComplete](../../aspose.email.calendar/task/percentcomplete/) { get; set; } | 获取或设置任务已完成的百分比。 |
| [Priority](../../aspose.email.calendar/task/priority/) { get; set; } | 获取或设置任务的优先级。 |
| [RelatedTo](../../aspose.email.calendar/task/relatedto/) { get; set; } | 获取或设置相关日历项的唯一标识符（iCalendar RELATED-TO 属性）。 |
| [SequenceId](../../aspose.email.calendar/task/sequenceid/) { get; set; } | 获取或设置任务的修订序列号（iCalendar SEQUENCE 属性）。 |
| [StartDate](../../aspose.email.calendar/task/startdate/) { get; set; } | 获取或设置任务的开始日期。 |
| [Status](../../aspose.email.calendar/task/status/) { get; set; } | 获取或设置用户在任务上的进度状态。 |
| [Subject](../../aspose.email.calendar/task/subject/) { get; set; } | 获取或设置任务的主题。 |
| [UniqueId](../../aspose.email.calendar/task/uniqueid/) { get; set; } | 获取或设置任务的唯一标识符（iCalendar UID 属性）。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [Load](../../aspose.email.calendar/task/load/#load)(Stream) | 从 iCalendar (ICS) 数据流中加载任务。 |
| static [Load](../../aspose.email.calendar/task/load/#load_1)(string) | 从 iCalendar (ICS) 文件中加载任务。 |
| [Dispose](../../aspose.email.calendar/task/dispose/)() | 释放任务使用的资源，包括其附件。 |
| [Request](../../aspose.email.calendar/task/request/)() | 创建用于通过电子邮件发送的任务请求。 |
| virtual [Save](../../aspose.email.calendar/task/save/#save)(Stream) | 以 iCalendar (ICS) 格式将任务保存到流中。 |
| virtual [Save](../../aspose.email.calendar/task/save/#save_3)(string) | 将任务保存到 iCalendar (ICS) 文件中。 |
| virtual [Save](../../aspose.email.calendar/task/save/#save_1)(Stream, TaskSaveOptions) | 使用指定的选项将任务保存到流中。 |
| virtual [Save](../../aspose.email.calendar/task/save/#save_4)(string, TaskSaveOptions) | 使用指定的选项将任务保存到文件中。 |

## 备注

任务描述一项待完成的工作：它的内容、开始时间、截止时间、负责人以及进展程度。不同于 [`Appointment`](../appointment/)，任务不会占用日历中的时间段，也不会使所有者忙碌。

使用 [`Load`](./load/) 从 ICS 文件读取任务，使用 [`Save`](./save/) 将其写回，可选择保存为 iCalendar（[`TaskIcsSaveOptions`](../taskicssaveoptions/)）或 Outlook 消息（[`TaskMsgSaveOptions`](../taskmsgsaveoptions/)）。要通过电子邮件发送任务，请将 [`Request`](./request/) 返回的 [`AlternateView`](../../aspose.email/alternateview/) 添加到 [`MailMessage`](../../aspose.email/mailmessage/) 中。

该类拥有其 [`Attachments`](./attachments/)，因此在实例不再需要时请释放它。

## 示例

此示例创建任务、分配任务并将其保存为 ICS 文件。

[C#]

```csharp
using (var task = new Task())
{
    task.Subject = "Review the API documentation";
    task.StartDate = new DateTime(2026, 10, 31);
    task.DueDate = new DateTime(2026, 11, 7);
    task.Status = TaskStatus.InProgress;
    task.PercentComplete = 25;
    task.Organizer = new MailAddress("organizer@domain.com");
    task.Attendees = new MailAddressCollection();
    task.Attendees.Add(new MailAddress("assignee@domain.com"));

    task.Save("task.ics", new TaskIcsSaveOptions());
}
```

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


