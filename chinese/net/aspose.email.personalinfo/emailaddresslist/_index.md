---
title: "类 EmailAddressList"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.EmailAddressList 类。联系人中 EmailAddress 对象的集合"
type: docs
weight: 18370
url: /zh/net/aspose.email.personalinfo/emailaddresslist/
---
## EmailAddressList class

联系人中 [`EmailAddress`](../emailaddress/) 对象的集合。

```csharp
public class EmailAddressList : IList<EmailAddress>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [EmailAddressList](emailaddresslist/)() | 初始化 `EmailAddressList` 类的一个新的空实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Count](../../aspose.email.personalinfo/emailaddresslist/count/) { get; } | 获取 ICollection 中包含的元素数量。 |
| [Email](../../aspose.email.personalinfo/emailaddresslist/email/) { get; set; } | 默认 email3 地址。 |
| [Email1](../../aspose.email.personalinfo/emailaddresslist/email1/) { get; set; } | 默认 email1 地址。 |
| [Email2](../../aspose.email.personalinfo/emailaddresslist/email2/) { get; set; } | 默认 email2 地址。 |
| [Email3](../../aspose.email.personalinfo/emailaddresslist/email3/) { get; set; } | 默认 email3 地址。 |
| [Home](../../aspose.email.personalinfo/emailaddresslist/home/) { get; set; } | 默认家庭电子邮件地址。 |
| [IsReadOnly](../../aspose.email.personalinfo/emailaddresslist/isreadonly/) { get; } | 获取一个值，指示列表是否为只读。 |
| [Item](../../aspose.email.personalinfo/emailaddresslist/item/) { get; set; } | 指定类别的默认电子邮件地址。（2 个索引器） |
| [SyncRoot](../../aspose.email.personalinfo/emailaddresslist/syncroot/) { get; } | 获取可用于同步访问 ICollection 的对象。 |
| [Work](../../aspose.email.personalinfo/emailaddresslist/work/) { get; set; } | 默认工作电子邮件地址。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Add](../../aspose.email.personalinfo/emailaddresslist/add/)(EmailAddress) | 在列表末尾添加电子邮件地址。 |
| [Clear](../../aspose.email.personalinfo/emailaddresslist/clear/)() | 从列表中移除所有项。 |
| [Contains](../../aspose.email.personalinfo/emailaddresslist/contains/)(EmailAddress) | 确定列表是否包含特定值。 |
| [CopyTo](../../aspose.email.personalinfo/emailaddresslist/copyto/)(EmailAddress[], int) | 将元素复制到数组中，从特定的数组索引开始。 |
| [GetEnumerator](../../aspose.email.personalinfo/emailaddresslist/getenumerator/)() | 返回遍历集合的枚举器。 |
| [IndexOf](../../aspose.email.personalinfo/emailaddresslist/indexof/)(EmailAddress) | 确定列表中特定项的索引。 |
| [Insert](../../aspose.email.personalinfo/emailaddresslist/insert/)(int, EmailAddress) | 在指定索引处向列表插入一项。 |
| [Remove](../../aspose.email.personalinfo/emailaddresslist/remove/)(EmailAddress) | 从列表中移除特定电子邮件地址的第一次出现。 |
| [RemoveAt](../../aspose.email.personalinfo/emailaddresslist/removeat/)(int) | 移除指定索引处的列表项。 |

## 备注

此类提供强类型的电子邮件地址列表，并具有便捷属性以访问常见类别（工作、家庭、Email1-3）。每个类别可以有一个首选电子邮件地址，该地址使用 [`Prefered`](../emailaddress/prefered/) 标记为 `true`。

使用 [`EmailAddresses`](../contact/emailaddresses/) 来访问联系人的电子邮件地址集合。

## 示例

[C#]

```csharp
var contact = new Contact();

// 使用便捷属性设置工作电子邮件
contact.EmailAddresses.Work = new EmailAddress("john.doe@company.com");

// 使用便利属性设置家庭电子邮件
contact.EmailAddresses.Home = new EmailAddress("john.doe@gmail.com");

// 添加自定义类别电子邮件
var customEmail = new EmailAddress("client@company.com");
customEmail.Category = new EmailAddressCategory("Client");
contact.EmailAddresses.Add(customEmail);

// 按类别访问电子邮件
var workEmail = contact.EmailAddresses.Work;
var homeEmail = contact.EmailAddresses.Home;
```

### 另请参见

* class [EmailAddress](../emailaddress/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


