---
title: "类 ExchangeTask"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Exchange.WebService.ExchangeTask 类。表示 Exchange 任务信息。"
type: docs
weight: 2430
url: /zh/net/aspose.email.clients.exchange.webservice/exchangetask/
---
## ExchangeTask class

表示 Exchange 任务信息。

```csharp
public sealed class ExchangeTask : Task
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ExchangeTask](exchangetask/)() | 初始化 `ExchangeTask` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [ActualWork](../../aspose.email.clients.exchange.webservice/exchangetask/actualwork/) { get; set; } | 获取或设置任务实际花费的时间量（分钟）。 |
| [Attachments](../../aspose.email.calendar/task/attachments/) { get; set; } | 获取或设置附加到任务的文件。 |
| [Attendees](../../aspose.email.calendar/task/attendees/) { get; set; } | 获取或设置任务的与会者（受让人）。 |
| [BillingInformation](../../aspose.email.clients.exchange.webservice/exchangetask/billinginformation/) { get; set; } | 获取或设置任务的计费信息。 |
| [Body](../../aspose.email.calendar/task/body/) { get; set; } | 获取或设置任务的纯文本正文。 |
| [Companies](../../aspose.email.clients.exchange.webservice/exchangetask/companies/) { get; set; } | 获取或设置与任务关联的公司集合。 |
| [CompletionDate](../../aspose.email.clients.exchange.webservice/exchangetask/completiondate/) { get; set; } | 获取或设置用户完成任务工作的日期。 |
| [DueDate](../../aspose.email.calendar/task/duedate/) { get; set; } | 获取或设置用户期望任务工作完成的日期。 |
| [HtmlBody](../../aspose.email.calendar/task/htmlbody/) { get; set; } | 获取或设置任务的 HTML 正文。 |
| [IsBodyHtml](../../aspose.email.clients.exchange.webservice/exchangetask/isbodyhtml/) { get; set; } | 获取或设置指示任务正文是否为 HTML 格式的值。 |
| [Location](../../aspose.email.calendar/task/location/) { get; set; } | 获取或设置任务的位置。 |
| [Method](../../aspose.email.calendar/task/method/) { get; set; } | 获取或设置任务的 iTIP 方法，例如请求或发布。 |
| [Mileage](../../aspose.email.clients.exchange.webservice/exchangetask/mileage/) { get; set; } | 获取或设置任务的里程数。 |
| [Organizer](../../aspose.email.calendar/task/organizer/) { get; set; } | 获取或设置任务的组织者。 |
| [PercentComplete](../../aspose.email.calendar/task/percentcomplete/) { get; set; } | 获取或设置任务已完成的百分比。 |
| [Priority](../../aspose.email.calendar/task/priority/) { get; set; } | 获取或设置任务的优先级。 |
| [RecurrencePattern](../../aspose.email.clients.exchange.webservice/exchangetask/recurrencepattern/) { get; set; } | 获取或设置循环任务的重复信息。 |
| [RelatedTo](../../aspose.email.calendar/task/relatedto/) { get; set; } | 获取或设置相关日历项的唯一标识符（iCalendar RELATED-TO 属性）。 |
| [ReminderDate](../../aspose.email.clients.exchange.webservice/exchangetask/reminderdate/) { get; set; } | 获取或设置任务提醒日期。 |
| [SequenceId](../../aspose.email.calendar/task/sequenceid/) { get; set; } | 获取或设置任务的修订序列号（iCalendar SEQUENCE 属性）。 |
| [StartDate](../../aspose.email.calendar/task/startdate/) { get; set; } | 获取或设置任务的开始日期。 |
| [Status](../../aspose.email.clients.exchange.webservice/exchangetask/status/) { get; set; } | 获取或设置任务状态。（2 个属性） |
| [Subject](../../aspose.email.calendar/task/subject/) { get; set; } | 获取或设置任务的主题。 |
| [TotalWork](../../aspose.email.clients.exchange.webservice/exchangetask/totalwork/) { get; set; } | 获取或设置用户期望在任务上完成的工作总量。 |
| [UniqueId](../../aspose.email.calendar/task/uniqueid/) { get; set; } | 获取或设置任务的唯一标识符（iCalendar UID 属性）。 |
| [UniqueUri](../../aspose.email.clients.exchange.webservice/exchangetask/uniqueuri/) { get; set; } | 获取或设置任务的唯一 URI。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Dispose](../../aspose.email.calendar/task/dispose/)() | 释放任务使用的资源，包括其附件。 |
| [Request](../../aspose.email.calendar/task/request/)() | 创建用于通过电子邮件发送的任务请求。 |
| virtual [Save](../../aspose.email.calendar/task/save/)(Stream) | 以 iCalendar (ICS) 格式将任务保存到流中。 |
| virtual [Save](../../aspose.email.calendar/task/save/)(string) | 将任务保存到 iCalendar (ICS) 文件中。 |
| override [Save](../../aspose.email.clients.exchange.webservice/exchangetask/save/#save_2)(Stream, TaskSaveFormat) | 使用指定的格式将当前对象保存到给定的流中。 |
| virtual [Save](../../aspose.email.calendar/task/save/)(Stream, TaskSaveOptions) | 使用指定的选项将任务保存到流中。 |
| override [Save](../../aspose.email.clients.exchange.webservice/exchangetask/save/#save_5)(string, TaskSaveFormat) | 使用指定的格式将当前对象保存到文件中。 |
| virtual [Save](../../aspose.email.calendar/task/save/)(string, TaskSaveOptions) | 使用指定的选项将任务保存到文件中。 |

### 另请参见

* class [Task](../../aspose.email.calendar/task/)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../aspose.email.clients.exchange.webservice/)
* assembly [Aspose.Email](../../)


