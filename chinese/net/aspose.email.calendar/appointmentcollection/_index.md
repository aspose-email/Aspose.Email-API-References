---
title: "类 AppointmentCollection"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.AppointmentCollection 类。一个可以作为单元操作的 Appointment 对象集合"
type: docs
weight: 440
url: /zh/net/aspose.email.calendar/appointmentcollection/
---
## AppointmentCollection class

一个可以作为单元操作的 [`Appointment`](../appointment/) 对象集合。

```csharp
public class AppointmentCollection : List<Appointment>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [AppointmentCollection](appointmentcollection/#constructor)() | 初始化 `AppointmentCollection` 类的全新空实例。 |
| [AppointmentCollection](appointmentcollection/#constructor_1)(IEnumerable&lt;Appointment&gt;) | 初始化包含指定约会的 `AppointmentCollection` 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [implicit operator](../../aspose.email.calendar/appointmentcollection/op_implicit/) | 将约会数组转换为 `AppointmentCollection`。 |

## 备注

此集合类提供强类型的约会列表，可用于一起管理多个约会对象。它支持标准的集合操作，如添加、删除和遍历约会。

在处理多个约会或将约会数据绑定到 UI 控件时使用此集合。

## 示例

[C#]

```csharp
var collection = new AppointmentCollection();

// 将约会添加到集合中
var app1 = new Appointment("Meeting 1", new DateTime(2026, 10, 31, 9, 0, 0), 
    new DateTime(2026, 10, 31, 10, 0, 0), organizer, attendees);
collection.Add(app1);

var app2 = new Appointment("Meeting 2", new DateTime(2026, 10, 31, 11, 0, 0), 
    new DateTime(2026, 10, 31, 12, 0, 0), organizer, attendees);
collection.Add(app2);

// 遍历约会
foreach (var app in collection)
{
    Console.WriteLine(app.Summary);
}
```

### 另请参见

* class [Appointment](../appointment/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


