---
title: "类 EventCategory"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.EventCategory 类。表示联系人个人事件的类别，例如生日、纪念日或自定义"
type: docs
weight: 18380
url: /zh/net/aspose.email.personalinfo/eventcategory/
---
## EventCategory class

表示联系人个人事件的类别，例如 Birthday、Anniversary 或 Custom。

```csharp
public class EventCategory : IEquatable<EventCategory>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [EventCategory](eventcategory/)(string) | 使用 'Custom' 类别和指定的描述初始化 `EventCategory` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| static [Anniversary](../../aspose.email.personalinfo/eventcategory/anniversary/) { get; } | 获取联系人的结婚纪念日类别。 |
| static [Birthday](../../aspose.email.personalinfo/eventcategory/birthday/) { get; } | 获取联系人的生日类别。 |
| static [Custom](../../aspose.email.personalinfo/eventcategory/custom/) { get; } | 获取带有空描述的 'Custom' 类别。 |
| [Description](../../aspose.email.personalinfo/eventcategory/description/) { get; } | 获取事件的 'Custom' 类别的描述。 |
| [Value](../../aspose.email.personalinfo/eventcategory/value/) { get; } | 获取事件的类别。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [Equals](../../aspose.email.personalinfo/eventcategory/equals/#equals)(EventCategory) | 确定指定的类别是否等于当前类别。 |
| override [Equals](../../aspose.email.personalinfo/eventcategory/equals/#equals_1)(object) | 确定指定的对象是否等于当前对象。 |
| override [GetHashCode](../../aspose.email.personalinfo/eventcategory/gethashcode/)() | 返回此对象的哈希码。 |
| override [ToString](../../aspose.email.personalinfo/eventcategory/tostring/)() | 返回表示当前对象的字符串。 |
| [operator ==](../../aspose.email.personalinfo/eventcategory/op_equality/) | 确定指定的类别是否相等。 |
| [operator !=](../../aspose.email.personalinfo/eventcategory/op_inequality/) | 确定指定的类别是否不相等。 |

## 字段

| 名称 | 描述 |
| --- | --- |
| const [AnniversaryValue](../../aspose.email.personalinfo/eventcategory/anniversaryvalue/) | ‘Anniversary’ 类别的字符串值。 |
| const [BirthdayValue](../../aspose.email.personalinfo/eventcategory/birthdayvalue/) | ‘Birthday’ 类别的字符串值。 |
| const [CustomValue](../../aspose.email.personalinfo/eventcategory/customvalue/) | 'Custom' 类别的字符串值。 |

## 备注

此类提供预定义的类别值（Birthday、Anniversary），并通过构造函数支持自定义类别。使用 [`Category`](../customerevent/category/) 属性来指定联系人中事件的类别。

联系人的事件保存在 [`Events`](../contact/events/) 中，该属性还直接公开生日和结婚纪念日。

## 示例

[C#]

```csharp
var contact = new Contact();

// 添加联系人的生日
contact.Events.Add(new CustomerEvent
{
    Category = EventCategory.Birthday,
    Date = new DateTime(1980, 5, 17)
});

// 添加自定义类型的事件
contact.Events.Add(new CustomerEvent
{
    Category = new EventCategory("First working day"),
    Date = new DateTime(2015, 9, 1)
});
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


