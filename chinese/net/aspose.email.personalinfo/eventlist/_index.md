---
title: "类 EventList"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.EventList 类。一个针对联系人的 CustomerEvent 对象集合"
type: docs
weight: 18390
url: /zh/net/aspose.email.personalinfo/eventlist/
---
## EventList class

一个针对联系人的 [`CustomerEvent`](../customerevent/) 对象集合。

```csharp
public class EventList : IList<CustomerEvent>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [EventList](eventlist/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Anniversary](../../aspose.email.personalinfo/eventlist/anniversary/) { get; set; } | 获取或设置联系人的结婚纪念日。 |
| [Birthday](../../aspose.email.personalinfo/eventlist/birthday/) { get; set; } | 获取或设置联系人的生日。 |
| [Count](../../aspose.email.personalinfo/eventlist/count/) { get; } | 获取 ICollection 中包含的元素数量。 |
| [IsReadOnly](../../aspose.email.personalinfo/eventlist/isreadonly/) { get; } | 获取一个值，指示列表是否为只读。 |
| [Item](../../aspose.email.personalinfo/eventlist/item/) { get; set; } | 获取或设置指定索引处的元素。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Add](../../aspose.email.personalinfo/eventlist/add/)(CustomerEvent) | 在列表末尾添加一个事件。 |
| [Clear](../../aspose.email.personalinfo/eventlist/clear/)() | 从列表中移除所有项。 |
| [Contains](../../aspose.email.personalinfo/eventlist/contains/)(CustomerEvent) | 确定列表是否包含特定值。 |
| [CopyTo](../../aspose.email.personalinfo/eventlist/copyto/)(CustomerEvent[], int) | 将元素复制到数组中，从特定的数组索引开始。 |
| [GetEnumerator](../../aspose.email.personalinfo/eventlist/getenumerator/)() | 返回遍历集合的枚举器。 |
| [IndexOf](../../aspose.email.personalinfo/eventlist/indexof/)(CustomerEvent) | 确定列表中特定项的索引。 |
| [Insert](../../aspose.email.personalinfo/eventlist/insert/)(int, CustomerEvent) | 在指定索引处向列表插入一项。 |
| [Remove](../../aspose.email.personalinfo/eventlist/remove/)(CustomerEvent) | 从列表中移除特定事件的第一次出现。 |
| [RemoveAt](../../aspose.email.personalinfo/eventlist/removeat/)(int) | 移除指定索引处的列表项。 |

## 备注

此类提供了一个强类型的个人事件列表，并带有便利属性以访问两种最常见的事件，[`Birthday`](./birthday/) 和 [`Anniversary`](./anniversary/)。任何其他类型的事件将作为 [`CustomerEvent`](../customerevent/) 添加，并拥有其自己的类别。

使用 [`Events`](../contact/events/) 来访问联系人的事件。

## 示例

[C#]

```csharp
var contact = new Contact();

// 设置生日和结婚纪念日
contact.Events.Birthday = new DateTime(1980, 5, 17);
contact.Events.Anniversary = new DateTime(2005, 8, 2);

// 添加自定义类型的事件
contact.Events.Add(new CustomerEvent
{
    Category = new EventCategory("Graduation"),
    Date = new DateTime(2003, 6, 20)
});
```

### 另请参见

* class [CustomerEvent](../customerevent/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


