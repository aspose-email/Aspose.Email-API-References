---
title: "类 PostalAddress"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.PostalAddress 类。表示一个邮政地址，具有街道、城市、州/省、国家和邮政编码等属性"
type: docs
weight: 18480
url: /zh/net/aspose.email.personalinfo/postaladdress/
---
## PostalAddress class

表示具有街道、城市、州/省、国家和邮政编码属性的邮政地址。

```csharp
public class PostalAddress : IComparable<PostalAddress>, IEquatable<PostalAddress>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [PostalAddress](postaladdress/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Address](../../aspose.email.personalinfo/postaladdress/address/) { get; set; } | 获取或设置地址的单块文本。 |
| [Category](../../aspose.email.personalinfo/postaladdress/category/) { get; set; } | 获取或设置此邮政地址的类别。 |
| [City](../../aspose.email.personalinfo/postaladdress/city/) { get; set; } | 获取或设置地址的城市。 |
| [Country](../../aspose.email.personalinfo/postaladdress/country/) { get; set; } | 获取或设置地址的国家。 |
| [CountryCode](../../aspose.email.personalinfo/postaladdress/countrycode/) { get; set; } | 获取或设置地址的国家代码。 |
| [IsMailingAddress](../../aspose.email.personalinfo/postaladdress/ismailingaddress/) { get; set; } | 获取或设置一个值，以定义该地址是否可用于邮件投递。 |
| [PostalCode](../../aspose.email.personalinfo/postaladdress/postalcode/) { get; set; } | 获取或设置地址的邮政编码。 |
| [PostOfficeBox](../../aspose.email.personalinfo/postaladdress/postofficebox/) { get; set; } | 获取或设置地址的邮政信箱。 |
| [Prefered](../../aspose.email.personalinfo/postaladdress/prefered/) { get; set; } | 获取或设置一个值，该值定义此地址是否是其类别的首选地址。 |
| [StateOrProvince](../../aspose.email.personalinfo/postaladdress/stateorprovince/) { get; set; } | 获取或设置地址的州、省或地区。 |
| [Street](../../aspose.email.personalinfo/postaladdress/street/) { get; set; } | 获取或设置地址的街道。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [CompareTo](../../aspose.email.personalinfo/postaladdress/compareto/)(PostalAddress) | 比较当前实例与同类型的另一个对象，并返回一个整数，指示当前实例在排序顺序中是位于前、后还是与另一个对象相同位置。 |
| override [Equals](../../aspose.email.personalinfo/postaladdress/equals/#equals_2)(object) | 确定指定的 Object 是否等于当前的 Object。 |
| [Equals](../../aspose.email.personalinfo/postaladdress/equals/#equals)(PostalAddress) | 确定指定的地址是否等于当前地址。 |
| [Equals](../../aspose.email.personalinfo/postaladdress/equals/#equals_1)(PostalAddress, PostalAddress) | 确定指定的对象实例是否被视为相等。 |
| override [GetHashCode](../../aspose.email.personalinfo/postaladdress/gethashcode/#gethashcode)() | GetHashCode 为此对象返回哈希函数。 |
| virtual [GetHashCode](../../aspose.email.personalinfo/postaladdress/gethashcode/#gethashcode_1)(PostalAddress) | GetHashCode 为指定的对象返回哈希函数。 |
| override [ToString](../../aspose.email.personalinfo/postaladdress/tostring/)() | 返回表示当前对象的字符串。 |
| [operator ==](../../aspose.email.personalinfo/postaladdress/op_equality/) | 确定指定的对象是否相等。 |
| [operator !=](../../aspose.email.personalinfo/postaladdress/op_inequality/) | 确定指定的对象是否不相等。 |

## 备注

此类提供属性以存储完整的地址信息，包括街道地址、城市、州或省份、邮政编码、国家和国家代码。使用 [`Category`](./category/) 对地址进行分类（例如，工作、家庭），并使用 [`IsMailingAddress`](./ismailingaddress/) 指示是否应将其用于邮件投递。

在联系信息中使用此类来管理邮政地址，特别是在使用 [`PhysicalAddresses`](../contact/physicaladdresses/) 或 [`PostalAddressList`](../postaladdresslist/) 时。

## 示例

[C#]

```csharp
// 创建具有不同类别的邮政地址
var workAddress = new PostalAddress();
workAddress.Street = "123 Main Street";
workAddress.City = "New York";
workAddress.StateOrProvince = "NY";
workAddress.PostalCode = "10001";
workAddress.Country = "USA";
workAddress.CountryCode = "US";
workAddress.Category = PostalAddressCategory.Work;
workAddress.IsMailingAddress = true;
workAddress.Prefered = true;

// 添加到联系人
var contact = new Contact();
contact.PhysicalAddresses.Add(workAddress);
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


