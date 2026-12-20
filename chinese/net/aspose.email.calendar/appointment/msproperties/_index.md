---
title: "Appointment.MSProperties"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Appointment 属性。获取事件的 Microsoft 特定属性，即名称以 XMICROSOFT 开头的属性，按属性名键入。"
type: docs
weight: 190
url: /zh/net/aspose.email.calendar/appointment/msproperties/
---
## Appointment.MSProperties property

获取事件的 Microsoft 特定属性（名称以 X-MICROSOFT 开头的属性），以属性名称为键。

```csharp
public Dictionary<string, string> MSProperties { get; }
```

### Property Value

一个字典，其键为属性名，例如 "X-MICROSOFT-CDO-ALLDAYEVENT"，其值为从日历读取的原始属性值。

## 备注

在此类中有对应成员的属性，例如 [`MicrosoftBusyStatus`](../microsoftbusystatus/) 和 [`MicrosoftImportance`](../microsoftimportance/)，可通过这些成员更方便地读取和写入。对于没有对应成员的扩展，请使用此字典。

### 另请参见

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


