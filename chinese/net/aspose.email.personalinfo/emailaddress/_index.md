---
title: "类 EmailAddress"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.EmailAddress 类。表示具有类别、路由类型和首选项等附加属性的电子邮件地址。"
type: docs
weight: 18350
url: /zh/net/aspose.email.personalinfo/emailaddress/
---
## EmailAddress class

表示具有附加属性（如类别、路由类型和首选项）的电子邮件地址。

```csharp
public class EmailAddress : MailAddress, IComparable<EmailAddress>, IEquatable<EmailAddress>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [EmailAddress](emailaddress/#constructor)() | 初始化 `EmailAddress` 类的新实例。 |
| [EmailAddress](emailaddress/#constructor_1)(string) | 初始化 `EmailAddress` 类的新实例。 |
| [EmailAddress](emailaddress/#constructor_2)(string, string) | 初始化 `EmailAddress` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Address](../../aspose.email/mailaddress/address/) { get; set; } | 获取或设置电子邮件地址，例如 `john@example.com`。 |
| [Category](../../aspose.email.personalinfo/emailaddress/category/) { get; set; } | 获取或设置此电子邮件地址的类别。 |
| [Count](../../aspose.email/mailaddress/count/) { get; } | 获取地址的数量，始终为 1。结合索引器，它允许在需要列表的地方使用单个地址。 |
| [DisplayName](../../aspose.email/mailaddress/displayname/) { get; set; } | 获取或设置显示名称，例如 `John Smith`。 |
| [Host](../../aspose.email/mailaddress/host/) { get; } | 获取地址的主机部分：`@` 之后的部分。 |
| [Id](../../aspose.email/mailaddress/id/) { get; } | 获取该地址在来源服务器上的标识符，例如 Exchange。 |
| [Item](../../aspose.email/mailaddress/item/) { get; } | 获取地址本身；索引被忽略。 |
| [OriginalAddressString](../../aspose.email/mailaddress/originaladdressstring/) { get; } | 获取地址的原始形式，即它在消息中出现的样子，解析之前。 |
| [ParticipationStatus](../../aspose.email/mailaddress/participationstatus/) { get; set; } | 获取或设置与会者对会议请求的响应，当地址是会议与会者时。 |
| [Prefered](../../aspose.email.personalinfo/emailaddress/prefered/) { get; set; } | 获取或设置一个值，该值定义此地址是否是其类别的首选地址。 |
| [RoutingType](../../aspose.email.personalinfo/emailaddress/routingtype/) { get; set; } | 获取或设置电子邮件地址的路由类型。 |
| [User](../../aspose.email/mailaddress/user/) { get; } | 获取地址的用户部分：`@` 前的部分。 |
| [X500Address](../../aspose.email/mailaddress/x500address/) { get; } | 获取地址的 Exchange（X.500）形式，如果消息中有的话。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [CompareTo](../../aspose.email.personalinfo/emailaddress/compareto/)(EmailAddress) | 比较当前实例与同类型的另一个对象，并返回一个整数，指示当前实例在排序顺序中是位于前、后还是与另一个对象相同位置。 |
| [Equals](../../aspose.email.personalinfo/emailaddress/equals/#equals)(EmailAddress) | 确定指定的 Object 是否等于当前的 Object。 |
| override [Equals](../../aspose.email.personalinfo/emailaddress/equals/#equals_2)(object) | 确定指定的 Object 是否等于当前的 Object。 |
| [Equals](../../aspose.email.personalinfo/emailaddress/equals/#equals_1)(EmailAddress, EmailAddress) | 确定指定的对象实例是否被视为相等。 |
| override [GetHashCode](../../aspose.email.personalinfo/emailaddress/gethashcode/#gethashcode)() | GetHashCode 为此对象返回哈希函数。 |
| [GetHashCode](../../aspose.email.personalinfo/emailaddress/gethashcode/#gethashcode_1)(EmailAddress) | GetHashCode 为指定的对象返回哈希函数。 |
| override [ToString](../../aspose.email.personalinfo/emailaddress/tostring/)() | 返回表示当前对象的字符串。 |
| [operator ==](../../aspose.email.personalinfo/emailaddress/op_equality/) | 确定指定的对象是否相等。 |
| [operator !=](../../aspose.email.personalinfo/emailaddress/op_inequality/) | 确定指定的对象是否不相等。 |

## 备注

此类扩展了[`MailAddress`](../../aspose.email/mailaddress/)并添加了特定于联系人管理的属性，例如用于对电子邮件进行分类的[`Category`](./category/)（例如，工作、家庭、个人），用于指定投递方式的[`RoutingType`](./routingtype/)（例如，SMTP），以及用于标记主要电子邮件地址的[`Prefered`](./prefered/)。

使用此类来管理联系人信息中的电子邮件地址，尤其是在使用[`EmailAddresses`](../contact/emailaddresses/)或[`EmailAddressList`](../emailaddresslist/)时。

## 示例

[C#]

```csharp
// 创建具有不同类别的电子邮件地址
var workEmail = new EmailAddress("john.doe@company.com", "John Doe");
workEmail.Category = EmailAddressCategory.Work;
workEmail.RoutingType = "SMTP";
workEmail.Prefered = true;

var personalEmail = new EmailAddress("john.doe@gmail.com", "John Doe");
personalEmail.Category = EmailAddressCategory.Personal;
personalEmail.Prefered = false;

// 添加到联系人
var contact = new Contact();
contact.EmailAddresses.Add(workEmail);
contact.EmailAddresses.Add(personalEmail);
```

### 另请参见

* class [MailAddress](../../aspose.email/mailaddress/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


