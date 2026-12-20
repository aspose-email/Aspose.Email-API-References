---
title: "类 MapiCalendarSaveOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiCalendarSaveOptions 类。用于保存 MapiCalendar 的选项的基类。派生类选择格式"
type: docs
weight: 17020
url: /zh/net/aspose.email.mapi/mapicalendarsaveoptions/
---
## MapiCalendarSaveOptions class

用于保存 [`MapiCalendar`](../mapicalendar/) 选项的基类。派生类选择格式。

```csharp
public abstract class MapiCalendarSaveOptions
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [ProductId](../../aspose.email.mapi/mapicalendarsaveoptions/productid/) { get; set; } | 获取或设置创建 iCalendar 文件的产品标识符，该标识符写入其 `PRODID` 属性。 |
| [SaveFormat](../../aspose.email.mapi/mapicalendarsaveoptions/saveformat/) { get; } | 获取这些选项保存到的格式。 |
| static [DefaultIcs](../../aspose.email.mapi/mapicalendarsaveoptions/defaultics/) { get; } | 获取具有默认设置的新 iCalendar 保存选项。 |
| static [DefaultMsg](../../aspose.email.mapi/mapicalendarsaveoptions/defaultmsg/) { get; } | 获取具有默认设置的新 MSG 保存选项。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [FromSaveFormat](../../aspose.email.mapi/mapicalendarsaveoptions/fromsaveformat/)(AppointmentSaveFormat) | 获取指定格式的默认保存选项。 |

## 备注

使用 [`MapiCalendarIcsSaveOptions`](../mapicalendaricssaveoptions/) 进行 iCalendar，使用 [`MapiCalendarMsgSaveOptions`](../mapicalendarmsgsaveoptions/) 进行 MSG，或通过 [`DefaultIcs`](./defaultics/)、[`DefaultMsg`](./defaultmsg/) 或 [`FromSaveFormat`](./fromsaveformat/) 获取默认选项。

### 另请参见

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


