---
title: "类 PostalAddressList"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.PostalAddressList 类。 一个用于联系人的 PostalAddress 对象集合"
type: docs
weight: 18500
url: /zh/net/aspose.email.personalinfo/postaladdresslist/
---
## PostalAddressList class

用于联系人的 [`PostalAddress`](../postaladdress/) 对象集合。

```csharp
public class PostalAddressList : IList<PostalAddress>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [PostalAddressList](postaladdresslist/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Count](../../aspose.email.personalinfo/postaladdresslist/count/) { get; } | 获取 ICollection 中包含的元素数量。 |
| [HomeAddress](../../aspose.email.personalinfo/postaladdresslist/homeaddress/) { get; set; } | 获取或设置联系人的家庭地址。 |
| [IsReadOnly](../../aspose.email.personalinfo/postaladdresslist/isreadonly/) { get; } | 获取一个值，指示列表是否为只读。 |
| [Item](../../aspose.email.personalinfo/postaladdresslist/item/) { get; set; } | 获取或设置指定索引处的元素。 |
| [OtherAddress](../../aspose.email.personalinfo/postaladdresslist/otheraddress/) { get; set; } | 获取或设置联系人的地址，该地址既不是家庭地址也不是工作地址。 |
| [WorkAddress](../../aspose.email.personalinfo/postaladdresslist/workaddress/) { get; set; } | 获取或设置联系人的工作地址。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Add](../../aspose.email.personalinfo/postaladdresslist/add/)(PostalAddress) | 向列表末尾添加一个邮政地址。 |
| [Clear](../../aspose.email.personalinfo/postaladdresslist/clear/)() | 从列表中移除所有项。 |
| [Contains](../../aspose.email.personalinfo/postaladdresslist/contains/)(PostalAddress) | 确定列表是否包含特定值。 |
| [CopyTo](../../aspose.email.personalinfo/postaladdresslist/copyto/)(PostalAddress[], int) | 将元素复制到数组中，从特定的数组索引开始。 |
| [GetEnumerator](../../aspose.email.personalinfo/postaladdresslist/getenumerator/)() | 返回遍历集合的枚举器。 |
| [IndexOf](../../aspose.email.personalinfo/postaladdresslist/indexof/)(PostalAddress) | 确定列表中特定项的索引。 |
| [Insert](../../aspose.email.personalinfo/postaladdresslist/insert/)(int, PostalAddress) | 在指定索引处向列表插入一项。 |
| [Remove](../../aspose.email.personalinfo/postaladdresslist/remove/)(PostalAddress) | 从列表中移除特定邮政地址的第一次出现。 |
| [RemoveAt](../../aspose.email.personalinfo/postaladdresslist/removeat/)(int) | 移除指定索引处的列表项。 |

## 备注

此类提供了一个强类型的邮政地址列表，并具有用于访问常见类别（工作，家庭）的便利属性。每个类别可以有一个首选地址，使用 [`Prefered`](../postaladdress/prefered/) 标记为 `true`。

使用 [`PhysicalAddresses`](../contact/physicaladdresses/) 来访问联系人的邮政地址集合。

## 示例

[C#]

```csharp
var contact = new Contact();

// 使用便利属性设置工作地址。
contact.PhysicalAddresses.WorkAddress = new PostalAddress { 
    Street = "123 Main Street", 
    City = "New York" 
};

// 使用便利属性设置家庭地址。
contact.PhysicalAddresses.HomeAddress = new PostalAddress { 
    Street = "456 Oak Avenue", 
    City = "Los Angeles" 
};

// 按类别访问地址。
var workAddress = contact.PhysicalAddresses.WorkAddress;
var homeAddress = contact.PhysicalAddresses.HomeAddress;
```

### 另请参见

* class [PostalAddress](../postaladdress/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


