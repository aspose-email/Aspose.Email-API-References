---
title: "Task.Method"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Task 属性。获取或设置任务的 iTIP 方法，例如请求或发布。"
type: docs
weight: 90
url: /zh/net/aspose.email.calendar/task/method/
---
## Task.Method property

获取或设置任务的 iTIP 方法，例如请求或发布。

```csharp
public TIPMethod Method { get; set; }
```

### Property Value

一个 [`TIPMethod`](../../tipmethod/) 值；默认是 `TIPMethod.None`。

## 备注

该方法告诉收件人对任务的处理方式：`TIPMethod.Request` 表示分配，`TIPMethod.Reply` 表示回复分配，`TIPMethod.Cancel` 表示撤回。当值为 `TIPMethod.None` 时，保存任务会将 iCalendar METHOD 写为 PUBLISH。

### 另请参见

* enum [TIPMethod](../../tipmethod/)
* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)


