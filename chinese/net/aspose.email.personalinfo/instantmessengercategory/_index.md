---
title: "类 InstantMessengerCategory"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.InstantMessengerCategory 类。表示即时通讯地址的服务，例如 Skype、Jabber 或 Custom。"
type: docs
weight: 18430
url: /zh/net/aspose.email.personalinfo/instantmessengercategory/
---
## InstantMessengerCategory class

表示即时通讯地址的服务，例如 Skype、Jabber 或 Custom。

```csharp
public class InstantMessengerCategory : IEquatable<InstantMessengerCategory>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [InstantMessengerCategory](instantmessengercategory/)(string) | 使用 'Custom' 类别和指定的描述初始化 `InstantMessengerCategory` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| static [AIM](../../aspose.email.personalinfo/instantmessengercategory/aim/) { get; } | 获取 AOL Instant Messenger (AIM) 帐户的类别。 |
| static [Custom](../../aspose.email.personalinfo/instantmessengercategory/custom/) { get; } | 获取带有空描述的 'Custom' 类别。 |
| static [GoogleTalk](../../aspose.email.personalinfo/instantmessengercategory/googletalk/) { get; } | 获取 Google Talk 帐户的类别。 |
| static [ICQ](../../aspose.email.personalinfo/instantmessengercategory/icq/) { get; } | 获取 ICQ 帐户的类别。 |
| static [ImAddress1](../../aspose.email.personalinfo/instantmessengercategory/imaddress1/) { get; } | 获取联系人的第一个通用即时通讯地址的类别。 |
| static [ImAddress2](../../aspose.email.personalinfo/instantmessengercategory/imaddress2/) { get; } | 获取联系人的第二个通用即时通讯地址的类别。 |
| static [ImAddress3](../../aspose.email.personalinfo/instantmessengercategory/imaddress3/) { get; } | 获取联系人第三个通用即时通讯地址的类别。 |
| static [Jabber](../../aspose.email.personalinfo/instantmessengercategory/jabber/) { get; } | 获取 Jabber (XMPP) 帐户的类别。 |
| static [MSN](../../aspose.email.personalinfo/instantmessengercategory/msn/) { get; } | 获取 MSN Messenger 帐户的类别。 |
| static [QQ](../../aspose.email.personalinfo/instantmessengercategory/qq/) { get; } | 获取腾讯 QQ 帐户的类别。 |
| static [Skype](../../aspose.email.personalinfo/instantmessengercategory/skype/) { get; } | 获取 Skype 帐户的类别。 |
| static [Yahoo](../../aspose.email.personalinfo/instantmessengercategory/yahoo/) { get; } | 获取 Yahoo! Messenger 帐户的类别。 |
| [Description](../../aspose.email.personalinfo/instantmessengercategory/description/) { get; } | 获取即时通讯地址的 'Custom' 类别的描述。 |
| [Value](../../aspose.email.personalinfo/instantmessengercategory/value/) { get; } | 获取即时通讯地址的类别。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [Equals](../../aspose.email.personalinfo/instantmessengercategory/equals/#equals)(InstantMessengerCategory) | 确定指定的类别是否等于当前类别。 |
| override [Equals](../../aspose.email.personalinfo/instantmessengercategory/equals/#equals_1)(object) | 确定指定的对象是否等于当前对象。 |
| override [GetHashCode](../../aspose.email.personalinfo/instantmessengercategory/gethashcode/)() | 返回此对象的哈希码。 |
| override [ToString](../../aspose.email.personalinfo/instantmessengercategory/tostring/)() | 返回表示当前对象的字符串。 |
| [operator ==](../../aspose.email.personalinfo/instantmessengercategory/op_equality/) | 确定指定的类别是否相等。 |
| [operator !=](../../aspose.email.personalinfo/instantmessengercategory/op_inequality/) | 确定指定的类别是否不相等。 |

## 字段

| 名称 | 描述 |
| --- | --- |
| const [AIMValue](../../aspose.email.personalinfo/instantmessengercategory/aimvalue/) | 'AIM' 类别的字符串值。 |
| const [CustomValue](../../aspose.email.personalinfo/instantmessengercategory/customvalue/) | 'Custom' 类别的字符串值。 |
| const [GoogleTalkValue](../../aspose.email.personalinfo/instantmessengercategory/googletalkvalue/) | 'GoogleTalk' 类别的字符串值。 |
| const [ICQValue](../../aspose.email.personalinfo/instantmessengercategory/icqvalue/) | 'ICQ' 类别的字符串值。 |
| const [ImAddress1Value](../../aspose.email.personalinfo/instantmessengercategory/imaddress1value/) | 'ImAddress1' 类别的字符串值。 |
| const [ImAddress2Value](../../aspose.email.personalinfo/instantmessengercategory/imaddress2value/) | 'ImAddress2' 类别的字符串值。 |
| const [ImAddress3Value](../../aspose.email.personalinfo/instantmessengercategory/imaddress3value/) | 'ImAddress3' 类别的字符串值。 |
| const [JabberValue](../../aspose.email.personalinfo/instantmessengercategory/jabbervalue/) | 'Jabber' 类别的字符串值。 |
| const [MSNValue](../../aspose.email.personalinfo/instantmessengercategory/msnvalue/) | 'MSN' 类别的字符串值。 |
| const [QQValue](../../aspose.email.personalinfo/instantmessengercategory/qqvalue/) | 'QQ' 类别的字符串值。 |
| const [SkypeValue](../../aspose.email.personalinfo/instantmessengercategory/skypevalue/) | 'Skype' 类别的字符串值。 |
| const [YahooValue](../../aspose.email.personalinfo/instantmessengercategory/yahoovalue/) | 'Yahoo' 类别的字符串值。 |

## 备注

此类提供常用消息服务（GoogleTalk、AIM、Yahoo、Skype、QQ、MSN、ICQ、Jabber）的预定义类别值，针对 Microsoft Outlook 存储的三个通用槽位（ImAddress1 到 ImAddress3），并通过构造函数支持自定义类别。使用 [`Category`](../instantmessengeraddress/category/) 属性来指定地址的服务。

联系人的即时通讯地址保存在 [`InstantMessengers`](../contact/instantmessengers/)，它还直接公开常用服务。

## 示例

[C#]

```csharp
var contact = new Contact();

// 添加 Skype 地址
contact.InstantMessengers.Add(new InstantMessengerAddress
{
    Address = "john.doe.skype",
    Category = InstantMessengerCategory.Skype
});

// 添加一个不属于任何预定义类别的服务地址
contact.InstantMessengers.Add(new InstantMessengerAddress
{
    Address = "@john_doe:matrix.org",
    Category = new InstantMessengerCategory("Matrix")
});
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


