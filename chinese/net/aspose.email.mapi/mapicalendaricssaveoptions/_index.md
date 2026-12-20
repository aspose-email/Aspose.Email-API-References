---
title: "类 MapiCalendarIcsSaveOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiCalendarIcsSaveOptions 类。将 MapiCalendar 保存为 iCalendar .ics 格式的选项"
type: docs
weight: 16910
url: /zh/net/aspose.email.mapi/mapicalendaricssaveoptions/
---
## MapiCalendarIcsSaveOptions class

将 [`MapiCalendar`](../mapicalendar/) 保存为 iCalendar (.ics) 格式的选项。

```csharp
public class MapiCalendarIcsSaveOptions : MapiCalendarSaveOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiCalendarIcsSaveOptions](mapicalendaricssaveoptions/)() | 初始化 `MapiCalendarIcsSaveOptions` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [KeepOriginalDateTimeStamp](../../aspose.email.mapi/mapicalendaricssaveoptions/keeporiginaldatetimestamp/) { get; set; } | 获取或设置一个值，指示是否将项目的原始日期时间戳 (`DTSTAMP`) 写入，而不是保存时间。 |
| [ProductId](../../aspose.email.mapi/mapicalendarsaveoptions/productid/) { get; set; } | 获取或设置创建 iCalendar 文件的产品标识符，该标识符写入其 `PRODID` 属性。 |
| [SaveFormat](../../aspose.email.mapi/mapicalendarsaveoptions/saveformat/) { get; } | 获取这些选项保存到的格式。 |

## 备注

将实例传递给 [`Save`](../mapicalendar/save/)。[`KeepOriginalDateTimeStamp`](./keeporiginaldatetimestamp/) 保持项目的 `DTSTAMP`，继承的 [`ProductId`](../mapicalendarsaveoptions/productid/) 设置文件的 `PRODID`。

### 另请参见

* class [MapiCalendarSaveOptions](../mapicalendarsaveoptions/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


