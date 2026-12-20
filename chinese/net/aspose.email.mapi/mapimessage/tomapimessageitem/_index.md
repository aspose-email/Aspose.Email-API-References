---
title: "MapiMessage.ToMapiMessageItem"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiMessage 方法。将消息转换为与其消息类匹配的项类，例如针对 IPM.Contact 的 MapiContact"
type: docs
weight: 450
url: /zh/net/aspose.email.mapi/mapimessage/tomapimessageitem/
---
## MapiMessage.ToMapiMessageItem method

将消息转换为与其消息类匹配的项类，例如针对 `IPM.Contact` 的 [`MapiContact`](../../mapicontact/)。

```csharp
public IMapiMessageItem ToMapiMessageItem()
```

### 返回值

该项：[`MapiContact`](../../mapicontact/)、[`MapiCalendar`](../../mapicalendar/)、[`MapiTask`](../../mapitask/)、[`MapiNote`](../../mapinote/)、[`MapiJournal`](../../mapijournal/) 或 [`MapiDistributionList`](../../mapidistributionlist/)；对于 `IPM.Note`，为消息的副本。

### 异常

| 异常 | 条件 |
| --- | --- |
| NotSupportedException | 消息类不在受支持的类之列。 |

## 备注

受支持的消息类包括 `IPM.Note`、`IPM.Contact`、`IPM.DistList`、`IPM.Appointment`、`IPM.Schedule.Meeting`、`IPM.Task`、`IPM.StickyNote` 和 `IPM.Activity`。在调用之前检查 [`SupportedType`](../../mapimessageitembase/supportedtype/) 以避免异常。

### 另请参见

* interface [IMapiMessageItem](../../imapimessageitem/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


