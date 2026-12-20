---
title: "类 PhoneNumber"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.PhoneNumber 类。表示一个带有额外属性（如类别和首选项）的电话号码。"
type: docs
weight: 18450
url: /zh/net/aspose.email.personalinfo/phonenumber/
---
## PhoneNumber class

表示具有附加属性（如类别和首选项）的电话号码。

```csharp
public class PhoneNumber : IComparable<PhoneNumber>, IEquatable<PhoneNumber>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [PhoneNumber](phonenumber/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Category](../../aspose.email.personalinfo/phonenumber/category/) { get; set; } | 获取或设置此条目的类别。 |
| [Number](../../aspose.email.personalinfo/phonenumber/number/) { get; set; } | 获取或设置电话号码。 |
| [Prefered](../../aspose.email.personalinfo/phonenumber/prefered/) { get; set; } | 获取或设置一个值，以定义此条目是否为其类别中的首选项。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [CompareTo](../../aspose.email.personalinfo/phonenumber/compareto/)(PhoneNumber) | 比较当前实例与同类型的另一个对象，并返回一个整数，指示当前实例在排序顺序中是位于前、后还是与另一个对象相同位置。 |
| override [Equals](../../aspose.email.personalinfo/phonenumber/equals/#equals_2)(object) | 确定指定的 Object 是否等于当前的 Object。 |
| [Equals](../../aspose.email.personalinfo/phonenumber/equals/#equals)(PhoneNumber) | 确定指定的 Object 是否等于当前的 Object。 |
| [Equals](../../aspose.email.personalinfo/phonenumber/equals/#equals_1)(PhoneNumber, PhoneNumber) | 确定指定的对象实例是否被视为相等。 |
| override [GetHashCode](../../aspose.email.personalinfo/phonenumber/gethashcode/#gethashcode)() | GetHashCode 为此对象返回哈希函数。 |
| virtual [GetHashCode](../../aspose.email.personalinfo/phonenumber/gethashcode/#gethashcode_1)(PhoneNumber) | GetHashCode 为指定的对象返回哈希函数。 |
| override [ToString](../../aspose.email.personalinfo/phonenumber/tostring/)() | 返回表示当前对象的字符串。 |
| [operator ==](../../aspose.email.personalinfo/phonenumber/op_equality/) | 确定指定的对象是否相等。 |
| [operator !=](../../aspose.email.personalinfo/phonenumber/op_inequality/) | 确定指定的对象是否不相等。 |

## 备注

此类提供属性，可按类别（例如，工作、家庭、移动、传真）对电话号码进行分类，并将电话号码标记为首选。使用 [`Number`](./number/) 存储实际电话号码，使用 [`Category`](./category/) 指定其类型。

在联系信息中使用此类管理电话号码，尤其是在使用 [`PhoneNumbers`](../contact/phonenumbers/) 或 [`PhoneNumberList`](../phonenumberlist/) 时。

## 示例

[C#]

```csharp
// 创建具有不同类别的电话号码
var workPhone = new PhoneNumber();
workPhone.Number = "+1 (555) 123-4567";
workPhone.Category = PhoneNumberCategory.Work;
workPhone.Prefered = true;

var mobilePhone = new PhoneNumber();
mobilePhone.Number = "+1 (555) 987-6543";
mobilePhone.Category = PhoneNumberCategory.Mobile;
mobilePhone.Prefered = false;

// 添加到联系人
var contact = new Contact();
contact.PhoneNumbers.Add(workPhone);
contact.PhoneNumbers.Add(mobilePhone);
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


