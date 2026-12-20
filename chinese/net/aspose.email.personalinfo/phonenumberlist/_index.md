---
title: "类 PhoneNumberList"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.PhoneNumberList 类。联系人的一组 PhoneNumber 对象。"
type: docs
weight: 18470
url: /zh/net/aspose.email.personalinfo/phonenumberlist/
---
## PhoneNumberList class

联系人的一组 [`PhoneNumber`](../phonenumber/) 对象。

```csharp
public class PhoneNumberList : IList<PhoneNumber>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [PhoneNumberList](phonenumberlist/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Assistant](../../aspose.email.personalinfo/phonenumberlist/assistant/) { get; set; } | 获取或设置联系人的助理电话号码。 |
| [Callback](../../aspose.email.personalinfo/phonenumberlist/callback/) { get; set; } | 获取或设置联系人的回拨电话号码。 |
| [Car](../../aspose.email.personalinfo/phonenumberlist/car/) { get; set; } | 获取或设置联系人的车载电话号码。 |
| [Company](../../aspose.email.personalinfo/phonenumberlist/company/) { get; set; } | 获取或设置联系人的公司主电话号码。 |
| [Count](../../aspose.email.personalinfo/phonenumberlist/count/) { get; } | 获取 ICollection 中包含的元素数量。 |
| [Custom](../../aspose.email.personalinfo/phonenumberlist/custom/) { get; set; } | 获取或设置联系人的未预定义类别的电话号码。 |
| [Fax](../../aspose.email.personalinfo/phonenumberlist/fax/) { get; set; } | 获取或设置联系人的传真号码。 |
| [Home](../../aspose.email.personalinfo/phonenumberlist/home/) { get; set; } | 获取或设置联系人的住宅电话号码。 |
| [HomeFax](../../aspose.email.personalinfo/phonenumberlist/homefax/) { get; set; } | 获取或设置联系人的住宅传真号码。 |
| [Isdn](../../aspose.email.personalinfo/phonenumberlist/isdn/) { get; set; } | 获取或设置联系人的 ISDN 电话号码。 |
| [IsReadOnly](../../aspose.email.personalinfo/phonenumberlist/isreadonly/) { get; } | 获取一个值，指示列表是否为只读。 |
| [Item](../../aspose.email.personalinfo/phonenumberlist/item/) { get; set; } | 获取或设置指定索引处的元素。 |
| [Mobile](../../aspose.email.personalinfo/phonenumberlist/mobile/) { get; set; } | 获取或设置联系人的移动电话号码。 |
| [Pager](../../aspose.email.personalinfo/phonenumberlist/pager/) { get; set; } | 获取或设置联系人的传呼机号码。 |
| [Prefered](../../aspose.email.personalinfo/phonenumberlist/prefered/) { get; set; } | 获取或设置联系人的主要电话号码。 |
| [Radio](../../aspose.email.personalinfo/phonenumberlist/radio/) { get; set; } | 获取或设置联系人的无线电话号码。 |
| [Telex](../../aspose.email.personalinfo/phonenumberlist/telex/) { get; set; } | 获取或设置联系人的电传号码。 |
| [TtyTdd](../../aspose.email.personalinfo/phonenumberlist/ttytdd/) { get; set; } | 获取或设置联系人的 TTY/TDD 号码。 |
| [Work](../../aspose.email.personalinfo/phonenumberlist/work/) { get; set; } | 获取或设置联系人的工作电话号码。 |
| [WorkFax](../../aspose.email.personalinfo/phonenumberlist/workfax/) { get; set; } | 获取或设置联系人的工作传真号码。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Add](../../aspose.email.personalinfo/phonenumberlist/add/)(PhoneNumber) | 在列表末尾添加一个电话号码。 |
| [Clear](../../aspose.email.personalinfo/phonenumberlist/clear/)() | 从列表中移除所有项。 |
| [Contains](../../aspose.email.personalinfo/phonenumberlist/contains/)(PhoneNumber) | 确定列表是否包含特定值。 |
| [CopyTo](../../aspose.email.personalinfo/phonenumberlist/copyto/)(PhoneNumber[], int) | 将元素复制到数组中，从特定的数组索引开始。 |
| [GetEnumerator](../../aspose.email.personalinfo/phonenumberlist/getenumerator/)() | 返回遍历集合的枚举器。 |
| [IndexOf](../../aspose.email.personalinfo/phonenumberlist/indexof/)(PhoneNumber) | 确定列表中特定项的索引。 |
| [Insert](../../aspose.email.personalinfo/phonenumberlist/insert/)(int, PhoneNumber) | 在指定索引处向列表插入一项。 |
| [Remove](../../aspose.email.personalinfo/phonenumberlist/remove/)(PhoneNumber) | 从列表中移除特定电话号码的第一次出现。 |
| [RemoveAt](../../aspose.email.personalinfo/phonenumberlist/removeat/)(int) | 移除指定索引处的列表项。 |

## 备注

此类提供了一个强类型的电话号码列表，并具有用于访问常见类别（家庭、工作、移动、传真、传呼等）的便捷属性。每个类别可以有一个首选电话号码，用 [`Prefered`](../phonenumber/prefered/) 标记为 `true`。

使用 [`PhoneNumbers`](../contact/phonenumbers/) 来访问联系人的电话号码集合。

## 示例

[C#]

```csharp
var contact = new Contact();

// 使用便捷属性设置工作电话
contact.PhoneNumbers.Work = "+1 (555) 123-4567";

// 使用便捷属性设置移动电话
contact.PhoneNumbers.Mobile = "+1 (555) 987-6543";

// 按类别访问电话
var workPhone = contact.PhoneNumbers.Work;
var mobilePhone = contact.PhoneNumbers.Mobile;
```

### 另请参见

* class [PhoneNumber](../phonenumber/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


