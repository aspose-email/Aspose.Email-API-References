---
title: "MapiCalendar.SetStateForced"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiCalendar 方法。设置日历对象的状态，覆盖任何默认行为。"
type: docs
weight: 280
url: /zh/net/aspose.email.mapi/mapicalendar/setstateforced/
---
## MapiCalendar.SetStateForced method

设置日历对象的状态，覆盖任何默认行为。

```csharp
public void SetStateForced(MapiCalendarState state)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 状态 | MapiCalendarState | 要应用于日历对象的新状态。 |

## 备注

默认情况下，当会议创建时，其状态为 Meeting。当会议在收件人的收件箱中收到时，状态会变为 Received，且其消息类被设置为 "IPM.Schedule.Meeting.Request"。手动使用此方法将状态设置为 Received 可能会导致项目未能正确发送给其他收件人。不过，这会使组织者信息在已保存的 MSG 文件中可见。

### 另请参见

* enum [MapiCalendarState](../../mapicalendarstate/)
* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)


