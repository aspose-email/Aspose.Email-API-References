---
title: "Task.PercentComplete"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Task 属性。 获取或设置任务完成的百分比"
type: docs
weight: 110
url: /zh/net/aspose.email.calendar/task/percentcomplete/
---
## Task.PercentComplete property

获取或设置任务已完成的百分比。

```csharp
public float PercentComplete { get; set; }
```

### Property Value

一个介于 0 到 100 之间的值，0 表示未完成任何工作，100 表示任务已完成。

## 备注

此值独立于 [`Status`](../status/)，因此在进度变化时同时设置两者，例如将 100 与 `TaskStatus.Complete` 一起设置。

### 另请参见

* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)


