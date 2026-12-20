---
title: "类 EmailAddressCategory"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.EmailAddressCategory 类。表示电子邮件地址的类别，例如 Home、Work 或 Custom。"
type: docs
weight: 18360
url: /zh/net/aspose.email.personalinfo/emailaddresscategory/
---
## EmailAddressCategory class

表示电子邮件地址的类别，例如 Home、Work 或 Custom。

```csharp
public class EmailAddressCategory : IEquatable<EmailAddressCategory>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [EmailAddressCategory](emailaddresscategory/)(string) | 使用“Custom”类别和指定的描述初始化 `EmailAddressCategory` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| static [Custom](../../aspose.email.personalinfo/emailaddresscategory/custom/) { get; } | 获取未被任何预定义类别覆盖的电子邮件地址的类别。 |
| static [Email](../../aspose.email.personalinfo/emailaddresscategory/email/) { get; } | 获取 Microsoft Exchange 使用的通用电子邮件类别，该类别不绑定到三个编号槽位中的任何一个。 |
| static [Email1](../../aspose.email.personalinfo/emailaddresscategory/email1/) { get; } | 获取 Microsoft Exchange 使用的三个电子邮件地址中的第一个的类别。 |
| static [Email2](../../aspose.email.personalinfo/emailaddresscategory/email2/) { get; } | 获取 Microsoft Exchange 使用的三个电子邮件地址中的第二个的类别。 |
| static [Email3](../../aspose.email.personalinfo/emailaddresscategory/email3/) { get; } | 获取 Microsoft Exchange 使用的三个电子邮件地址中的第三个的类别。 |
| static [Home](../../aspose.email.personalinfo/emailaddresscategory/home/) { get; } | 获取联系人个人电子邮件地址的类别。 |
| static [Work](../../aspose.email.personalinfo/emailaddresscategory/work/) { get; } | 获取联系人工作电子邮件地址的类别。 |
| [Description](../../aspose.email.personalinfo/emailaddresscategory/description/) { get; } | 获取电子邮件地址的“自定义”类别的描述。 |
| [Value](../../aspose.email.personalinfo/emailaddresscategory/value/) { get; } | 获取电子邮件地址的类别。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [Equals](../../aspose.email.personalinfo/emailaddresscategory/equals/#equals)(EmailAddressCategory) | 确定指定的类别是否等于当前类别。 |
| override [Equals](../../aspose.email.personalinfo/emailaddresscategory/equals/#equals_1)(object) | 确定指定的对象是否等于当前对象。 |
| override [GetHashCode](../../aspose.email.personalinfo/emailaddresscategory/gethashcode/)() | 返回此对象的哈希码。 |
| override [ToString](../../aspose.email.personalinfo/emailaddresscategory/tostring/)() | 返回表示当前对象的字符串。 |
| [operator ==](../../aspose.email.personalinfo/emailaddresscategory/op_equality/) | 确定指定的类别是否相等。 |
| [operator !=](../../aspose.email.personalinfo/emailaddresscategory/op_inequality/) | 确定指定的类别是否不相等。 |

## 字段

| 名称 | 描述 |
| --- | --- |
| const [CustomValue](../../aspose.email.personalinfo/emailaddresscategory/customvalue/) | 'Custom' 类别的字符串值。 |
| const [Email1Value](../../aspose.email.personalinfo/emailaddresscategory/email1value/) | ‘Email1’ 类别的字符串值。 |
| const [Email2Value](../../aspose.email.personalinfo/emailaddresscategory/email2value/) | ‘Email2’ 类别的字符串值。 |
| const [Email3Value](../../aspose.email.personalinfo/emailaddresscategory/email3value/) | ‘Email3’ 类别的字符串值。 |
| const [EmailValue](../../aspose.email.personalinfo/emailaddresscategory/emailvalue/) | ‘Email’ 类别的字符串值。 |
| const [HomeValue](../../aspose.email.personalinfo/emailaddresscategory/homevalue/) | “Home”类别的字符串值。 |
| const [WorkValue](../../aspose.email.personalinfo/emailaddresscategory/workvalue/) | “Work”类别的字符串值。 |

## 备注

此类提供预定义的类别值（Home、Work、Email1-3），并通过构造函数支持自定义类别。使用 [`Category`](../emailaddress/category/) 属性来指定联系人中电子邮件地址的类别。

预定义的类别对应 Microsoft Exchange 和其他联系人管理应用程序常用的电子邮件地址类型。

## 示例

[C#]

```csharp
// 创建具有不同类别的电子邮件地址
var workEmail = new EmailAddress("john.doe@company.com");
workEmail.Category = EmailAddressCategory.Work;

var personalEmail = new EmailAddress("john.doe@gmail.com");
personalEmail.Category = EmailAddressCategory.Home;

// 创建自定义类别
var customCategory = new EmailAddressCategory("Client");
var clientEmail = new EmailAddress("client@company.com");
clientEmail.Category = customCategory;
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


