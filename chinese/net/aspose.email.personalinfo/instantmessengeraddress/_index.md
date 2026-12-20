---
title: "类 InstantMessengerAddress"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.InstantMessengerAddress 类。表示具有类别和首选项属性的即时通讯地址。"
type: docs
weight: 18420
url: /zh/net/aspose.email.personalinfo/instantmessengeraddress/
---
## InstantMessengerAddress class

表示具有类别和首选项属性的即时通讯地址。

```csharp
public class InstantMessengerAddress : IComparable<InstantMessengerAddress>, 
    IEquatable<InstantMessengerAddress>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [InstantMessengerAddress](instantmessengeraddress/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Address](../../aspose.email.personalinfo/instantmessengeraddress/address/) { get; set; } | 获取或设置即时通讯地址。 |
| [Category](../../aspose.email.personalinfo/instantmessengeraddress/category/) { get; set; } | 获取或设置此条目的类别。 |
| [Prefered](../../aspose.email.personalinfo/instantmessengeraddress/prefered/) { get; set; } | 获取或设置一个值，以定义此条目是否为其类别中的首选项。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [CompareTo](../../aspose.email.personalinfo/instantmessengeraddress/compareto/)(InstantMessengerAddress) | 比较当前实例与同类型的另一个对象，并返回一个整数，指示当前实例在排序顺序中是位于前、后还是与另一个对象相同位置。 |
| [Equals](../../aspose.email.personalinfo/instantmessengeraddress/equals/#equals)(InstantMessengerAddress) | 确定指定的 Object 是否等于当前的 Object。 |
| override [Equals](../../aspose.email.personalinfo/instantmessengeraddress/equals/#equals_2)(object) | 确定指定的 Object 是否等于当前的 Object。 |
| [Equals](../../aspose.email.personalinfo/instantmessengeraddress/equals/#equals_1)(InstantMessengerAddress, InstantMessengerAddress) | 确定指定的对象实例是否被视为相等。 |
| override [GetHashCode](../../aspose.email.personalinfo/instantmessengeraddress/gethashcode/#gethashcode)() | GetHashCode 为此对象返回哈希函数。 |
| [GetHashCode](../../aspose.email.personalinfo/instantmessengeraddress/gethashcode/#gethashcode_1)(InstantMessengerAddress) | GetHashCode 为指定的对象返回哈希函数。 |
| override [ToString](../../aspose.email.personalinfo/instantmessengeraddress/tostring/)() | 返回表示当前对象的字符串。 |
| [operator ==](../../aspose.email.personalinfo/instantmessengeraddress/op_equality/) | 确定指定的对象是否相等。 |
| [operator !=](../../aspose.email.personalinfo/instantmessengeraddress/op_inequality/) | 确定指定的对象是否不相等。 |

## 备注

此类存储即时通讯账户信息，并使用 [`Category`](./category/) 属性对服务进行分类（例如 Skype、ICQ、Windows Live），使用 [`Prefered`](./prefered/) 标记主账户。

使用此类来管理联系人信息中的即时通讯联系人，尤其是在使用 [`InstantMessengers`](../contact/instantmessengers/) 或 [`InstantMessengerList`](../instantmessengerlist/) 时。

## 示例

[C#]

```csharp
// 创建具有不同类别的即时通讯地址
var skypeAccount = new InstantMessengerAddress();
skypeAccount.Address = "john.doe.skype";
skypeAccount.Category = InstantMessengerCategory.Skype;
skypeAccount.Prefered = true;

var windowsLive = new InstantMessengerAddress();
windowsLive.Address = "john.doe@hotmail.com";
windowsLive.Category = InstantMessengerCategory.WindowsLive;
windowsLive.Prefered = false;

// 添加到联系人
var contact = new Contact();
contact.InstantMessengers.Add(skypeAccount);
contact.InstantMessengers.Add(windowsLive);
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


