---
title: "类 CustomerEvent"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.CustomerEvent 类。表示联系人的个人事件，例如生日或结婚纪念日"
type: docs
weight: 18340
url: /zh/net/aspose.email.personalinfo/customerevent/
---
## CustomerEvent class

表示联系人的个人事件，例如生日或结婚纪念日。

```csharp
public class CustomerEvent : IComparable<CustomerEvent>, IEquatable<CustomerEvent>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [CustomerEvent](customerevent/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Category](../../aspose.email.personalinfo/customerevent/category/) { get; set; } | 获取或设置事件的类别。 |
| [Date](../../aspose.email.personalinfo/customerevent/date/) { get; set; } | 获取或设置事件的日期和时间。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [CompareTo](../../aspose.email.personalinfo/customerevent/compareto/)(CustomerEvent) | 比较当前实例与同类型的另一个对象，并返回一个整数，指示当前实例在排序顺序中是位于前、后还是与另一个对象相同位置。 |
| [Equals](../../aspose.email.personalinfo/customerevent/equals/#equals)(CustomerEvent) | 确定指定的事件是否等于当前事件。 |
| override [Equals](../../aspose.email.personalinfo/customerevent/equals/#equals_2)(object) | 确定指定的对象是否等于当前对象。 |
| [Equals](../../aspose.email.personalinfo/customerevent/equals/#equals_1)(CustomerEvent, CustomerEvent) | 确定指定的事件是否被视为相等。 |
| override [GetHashCode](../../aspose.email.personalinfo/customerevent/gethashcode/#gethashcode)() | 返回此对象的哈希码。 |
| [GetHashCode](../../aspose.email.personalinfo/customerevent/gethashcode/#gethashcode_1)(CustomerEvent) | 返回指定事件的哈希码。 |
| override [ToString](../../aspose.email.personalinfo/customerevent/tostring/)() | 返回表示当前对象的字符串。 |
| [operator ==](../../aspose.email.personalinfo/customerevent/op_equality/) | 确定指定的事件是否相等。 |
| [operator !=](../../aspose.email.personalinfo/customerevent/op_inequality/) | 确定指定的事件是否不相等。 |

## 备注

事件将日期与一个[`EventCategory`](../eventcategory/)配对，说明该日期代表什么。联系人的事件保存在[`Events`](../contact/events/)中，该集合还直接公开生日和结婚纪念日。

事件按日期进行比较和排序，因此可以按时间顺序对它们的列表进行排序。

## 示例

[C#]

```csharp
var contact = new Contact();

contact.Events.Add(new CustomerEvent
{
    Category = EventCategory.Birthday,
    Date = new DateTime(1980, 5, 17)
});

contact.Events.Add(new CustomerEvent
{
    Category = new EventCategory("Graduation"),
    Date = new DateTime(2003, 6, 20)
});
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


