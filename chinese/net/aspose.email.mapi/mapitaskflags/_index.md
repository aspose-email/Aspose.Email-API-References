---
title: "枚举 MapiTaskFlags"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiTaskFlags 枚举。定义任务的标志。值可以组合使用。"
type: docs
weight: 17660
url: /zh/net/aspose.email.mapi/mapitaskflags/
---
## MapiTaskFlags enumeration

定义任务的标志。可以组合这些值。

```csharp
[Flags]
public enum MapiTaskFlags
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| Complete | `1` | 任务已完成。 |
| Accepted | `2` | 受让人已回复任务请求。 |
| Updates | `4` | 当任务更改时，要求受让人发送更新。 |
| Recurring | `8` | 该任务具有循环。 |
| StatusOnComplete | `10` | 当任务完成时，要求受让人发送状态报告。 |
| DeadOccurrence | `20` | 不再生成此循环任务的后续实例。 |
| ResetReminder | `40` | 此循环任务的未来实例需要提醒。 |

### 另请参见

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


