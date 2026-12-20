---
title: "Task.Request"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Task 方法。 创建一个任务请求以通过电子邮件发送"
type: docs
weight: 200
url: /zh/net/aspose.email.calendar/task/request/
---
## Task.Request method

创建用于通过电子邮件发送的任务请求。

```csharp
public AlternateView Request()
```

### 返回值

一个带有 iCalendar 数据 (text/calendar) 的 [`AlternateView`](../../../aspose.email/alternateview/)，用于添加到 [`MailMessage`](../../../aspose.email/mailmessage/)。

## 备注

当 `Method` 为 `TIPMethod.Publish` 时，METHOD 为 PUBLISH，否则为 REQUEST。

## 示例

[C#]

```csharp
var task = new Task { Subject = "Review the API documentation" };
task.Organizer = new MailAddress("organizer@domain.com");
task.Attendees = new MailAddressCollection();
task.Attendees.Add(new MailAddress("assignee@domain.com"));

var message = new MailMessage("organizer@domain.com", "assignee@domain.com");
message.Subject = task.Subject;
message.AlternateViews.Add(task.Request());
```

### 另请参见

* class [AlternateView](../../../aspose.email/alternateview/)
* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)


