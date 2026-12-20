---
title: "枚举 MapiCalendarClientIntent"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiCalendarClientIntent 枚举。定义用户在会议上所采取的操作。可以组合这些值。"
type: docs
weight: 16850
url: /zh/net/aspose.email.mapi/mapicalendarclientintent/
---
## MapiCalendarClientIntent enumeration

定义用户对会议所采取的操作。可以组合这些值。

```csharp
[Flags]
public enum MapiCalendarClientIntent
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| Manager | `1` | 用户是会议对象的所有者。 |
| Delegate | `2` | 用户是代表，在委托人的日历文件夹中对会议对象进行操作。 |
| DeletedWithNoResponse | `4` | 用户删除了会议对象，未向组织者发送响应。 |
| DeletedExceptionWithNoResponse | `8` | 用户删除了循环系列的例外，未向组织者发送响应。 |
| RespondedTentative | `10` | 用户暂时接受了会议请求。 |
| RespondedAccept | `20` | 用户接受了会议请求。 |
| RespondedDecline | `40` | 用户拒绝了会议请求。 |
| ModifiedStartTime | `80` | 用户修改了开始时间。 |
| ModifiedEndTime | `100` | 用户修改了结束时间。 |
| ModifiedLocation | `200` | 用户更改了会议地点。 |
| RespondedExceptionDecline | `400` | 用户拒绝了循环系列的例外。 |
| Canceled | `800` | 用户取消了会议请求。 |
| ExceptionCanceled | `1000` | 用户取消了循环系列的例外。 |

### 另请参见

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


