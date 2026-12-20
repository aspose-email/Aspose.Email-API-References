---
title: "Task.DueDate"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Task 属性。获取或设置用户期望任务工作完成的日期。"
type: docs
weight: 60
url: /zh/net/aspose.email.calendar/task/duedate/
---
## Task.DueDate property

获取或设置用户期望任务工作完成的日期。

```csharp
public DateTime DueDate { get; set; }
```

### Property Value

任务的截止日期，写入 iCalendar 的 DUE 属性。

## 备注

截止日期不应早于[`StartDate`](../startdate/)。日历应用程序通常在此日期已过且[`Status`](../status/)不是 `TaskStatus.Complete` 时，将任务显示为逾期。

### 另请参见

* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)


