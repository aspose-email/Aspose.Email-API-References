---
title: "类 PostalAddressCategory"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.PostalAddressCategory 类。表示邮政地址的类别，例如家庭或工作。"
type: docs
weight: 18490
url: /zh/net/aspose.email.personalinfo/postaladdresscategory/
---
## PostalAddressCategory class

表示邮政地址的类别，例如 Home 或 Work。

```csharp
public class PostalAddressCategory : IEquatable<PostalAddressCategory>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [PostalAddressCategory](postaladdresscategory/)(string) | 使用“Custom”类别和指定的描述初始化 `PostalAddressCategory` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| static [Custom](../../aspose.email.personalinfo/postaladdresscategory/custom/) { get; } | 获取“Custom”类别，该类别标记既不是家庭地址也不是工作地址的地址。 |
| static [Home](../../aspose.email.personalinfo/postaladdresscategory/home/) { get; } | 获取联系人的家庭地址类别。 |
| static [Work](../../aspose.email.personalinfo/postaladdresscategory/work/) { get; } | 获取联系人的工作地址类别。 |
| [Description](../../aspose.email.personalinfo/postaladdresscategory/description/) { get; } | 获取邮政地址“Custom”类别的描述。 |
| [Value](../../aspose.email.personalinfo/postaladdresscategory/value/) { get; } | 获取邮政地址的类别。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [Equals](../../aspose.email.personalinfo/postaladdresscategory/equals/#equals_1)(object) | 确定指定的对象是否等于当前对象。 |
| virtual [Equals](../../aspose.email.personalinfo/postaladdresscategory/equals/#equals)(PostalAddressCategory) | 确定指定的类别是否等于当前类别。 |
| override [GetHashCode](../../aspose.email.personalinfo/postaladdresscategory/gethashcode/)() | 返回此对象的哈希码。 |
| override [ToString](../../aspose.email.personalinfo/postaladdresscategory/tostring/)() | 返回表示当前对象的字符串。 |
| [operator ==](../../aspose.email.personalinfo/postaladdresscategory/op_equality/) | 确定指定的类别是否相等。 |
| [operator !=](../../aspose.email.personalinfo/postaladdresscategory/op_inequality/) | 确定指定的类别是否不相等。 |

## 字段

| 名称 | 描述 |
| --- | --- |
| const [CustomValue](../../aspose.email.personalinfo/postaladdresscategory/customvalue/) | 'Custom' 类别的字符串值。 |
| const [HomeValue](../../aspose.email.personalinfo/postaladdresscategory/homevalue/) | “Home”类别的字符串值。 |
| const [WorkValue](../../aspose.email.personalinfo/postaladdresscategory/workvalue/) | “Work”类别的字符串值。 |

## 备注

此类提供预定义的类别值（Home、Work），并通过构造函数支持自定义类别。使用[`Category`](../postaladdress/category/)属性在联系人中指定邮政地址的类别。

预定义的类别对应于 Microsoft Exchange 和其他联系人管理应用程序使用的常见地址类型。

## 示例

[C#]

```csharp
// 创建具有不同类别的邮政地址
var workAddress = new PostalAddress();
workAddress.Street = "123 Main Street";
workAddress.City = "New York";
workAddress.Category = PostalAddressCategory.Work;

var homeAddress = new PostalAddress();
homeAddress.Street = "456 Oak Avenue";
homeAddress.City = "Los Angeles";
homeAddress.Category = PostalAddressCategory.Home;

// 创建自定义类别
var customCategory = new PostalAddressCategory("Vacation");
var vacationAddress = new PostalAddress();
vacationAddress.Street = "789 Beach Road";
vacationAddress.City = "Miami";
vacationAddress.Category = customCategory;
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


