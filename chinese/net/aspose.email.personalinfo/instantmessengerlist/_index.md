---
title: "InstantMessengerList 类"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.InstantMessengerList 类。联系人的一组 InstantMessengerAddress 对象。"
type: docs
weight: 18440
url: /zh/net/aspose.email.personalinfo/instantmessengerlist/
---
## InstantMessengerList class

联系人的一组 [`InstantMessengerAddress`](../instantmessengeraddress/) 对象。

```csharp
public class InstantMessengerList : IList<InstantMessengerAddress>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [InstantMessengerList](instantmessengerlist/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [AIM](../../aspose.email.personalinfo/instantmessengerlist/aim/) { get; set; } | 获取或设置联系人的 AOL Instant Messenger (AIM) 地址。 |
| [Count](../../aspose.email.personalinfo/instantmessengerlist/count/) { get; } | 获取 ICollection 中包含的元素数量。 |
| [GoogleTalk](../../aspose.email.personalinfo/instantmessengerlist/googletalk/) { get; set; } | 获取或设置联系人的 Google Talk 地址。 |
| [ICQ](../../aspose.email.personalinfo/instantmessengerlist/icq/) { get; set; } | 获取或设置联系人的 ICQ 地址。 |
| [IsReadOnly](../../aspose.email.personalinfo/instantmessengerlist/isreadonly/) { get; } | 获取一个值，指示列表是否为只读。 |
| [Item](../../aspose.email.personalinfo/instantmessengerlist/item/) { get; set; } | 获取或设置指定类别的联系人的即时通讯地址。（2 个索引器） |
| [Jabber](../../aspose.email.personalinfo/instantmessengerlist/jabber/) { get; set; } | 获取或设置联系人的 Jabber (XMPP) 地址。 |
| [MSN](../../aspose.email.personalinfo/instantmessengerlist/msn/) { get; set; } | 获取或设置联系人的 MSN Messenger 地址。 |
| [QQ](../../aspose.email.personalinfo/instantmessengerlist/qq/) { get; set; } | 获取或设置联系人的 Tencent QQ 地址。 |
| [Skype](../../aspose.email.personalinfo/instantmessengerlist/skype/) { get; set; } | 获取或设置联系人的 Skype 名称。 |
| [Yahoo](../../aspose.email.personalinfo/instantmessengerlist/yahoo/) { get; set; } | 获取或设置联系人的 Yahoo! Messenger 地址。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Add](../../aspose.email.personalinfo/instantmessengerlist/add/)(InstantMessengerAddress) | 在列表末尾添加一个即时通讯地址。 |
| [Clear](../../aspose.email.personalinfo/instantmessengerlist/clear/)() | 从列表中移除所有项。 |
| [Contains](../../aspose.email.personalinfo/instantmessengerlist/contains/)(InstantMessengerAddress) | 确定列表是否包含特定值。 |
| [CopyTo](../../aspose.email.personalinfo/instantmessengerlist/copyto/)(InstantMessengerAddress[], int) | 将元素复制到数组中，从特定的数组索引开始。 |
| [GetEnumerator](../../aspose.email.personalinfo/instantmessengerlist/getenumerator/)() | 返回遍历集合的枚举器。 |
| [IndexOf](../../aspose.email.personalinfo/instantmessengerlist/indexof/)(InstantMessengerAddress) | 确定列表中特定项的索引。 |
| [Insert](../../aspose.email.personalinfo/instantmessengerlist/insert/)(int, InstantMessengerAddress) | 在指定索引处向列表插入一项。 |
| [Remove](../../aspose.email.personalinfo/instantmessengerlist/remove/)(InstantMessengerAddress) | 从列表中移除特定即时通讯地址的第一次出现。 |
| [RemoveAt](../../aspose.email.personalinfo/instantmessengerlist/removeat/)(int) | 移除指定索引处的列表项。 |

## 备注

此类提供了一个强类型的即时通讯地址列表，并带有便利属性以访问常见的 IM 服务（Skype、MSN、Yahoo、QQ、ICQ、Google Talk、Jabber、AIM）。每个服务可以有一个首选地址，标记为 [`Prefered`](../instantmessengeraddress/prefered/) 并设置为 `true`。

使用 [`InstantMessengers`](../contact/instantmessengers/) 来访问联系人的即时通讯地址集合。

## 示例

[C#]

```csharp
var contact = new Contact();

// 使用便利属性设置 Skype
contact.InstantMessengers.Skype = "john.doe.skype";

// 使用便利属性设置 MSN
contact.InstantMessengers.MSN = "john.doe@hotmail.com";

// 按类别访问即时通讯
var skype = contact.InstantMessengers.Skype;
var msn = contact.InstantMessengers.MSN;
```

### 另请参见

* class [InstantMessengerAddress](../instantmessengeraddress/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


