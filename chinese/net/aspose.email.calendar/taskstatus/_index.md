---
title: "枚举 TaskStatus"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.TaskStatus 枚举。定义任务工作进度的程度"
type: docs
weight: 930
url: /zh/net/aspose.email.calendar/taskstatus/
---
## TaskStatus enumeration

定义任务工作进度的程度。

```csharp
public enum TaskStatus
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| NotStarted | `0` | 任务工作尚未开始。任务处于待处理或已安排未来工作。 |
| InProgress | `1` | 任务工作正在进行中。任务正被积极处理。 |
| Complete | `2` | 任务已完成。所有必需的工作已结束。 |
| Waiting | `3` | 任务正在等待他人。直到外部依赖解决之前，任务无法继续。 |
| Deferred | `4` | 任务工作已被推迟。任务被无限期延期或延迟。 |

## 备注

这些值跟踪任务在整个生命周期中的完成状态。使用[`Status`](../task/status/)属性来设置或检查任务的当前状态。

典型的任务进度为：NotStarted → InProgress → Complete，尽管任务也可以根据需要设置为 Waiting 或 Deferred。

## 示例

[C#]

```csharp
var task = new Task();
task.Subject = "Review project proposal";
task.Status = TaskStatus.InProgress;
task.PercentComplete = 50.0f;
```

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


