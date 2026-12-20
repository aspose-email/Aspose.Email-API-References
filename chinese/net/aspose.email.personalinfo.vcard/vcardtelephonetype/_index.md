---
title: "枚举 VCardTelephoneType"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardTelephoneType 枚举。枚举 vCard 可能包含的电话号码类型。"
type: docs
weight: 18800
url: /zh/net/aspose.email.personalinfo.vcard/vcardtelephonetype/
---
## VCardTelephoneType enumeration

枚举 VCard 可能包含的电话号码类型。

```csharp
[Flags]
public enum VCardTelephoneType
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 未指定类型。 |
| VOICE | `1` | 用于接听语音通话的号码。 |
| PREF | `2` | 在所有其他号码之前使用的号码。 |
| WORK | `4` | 联系人的工作地点号码。 |
| HOME | `8` | 联系人的家庭号码。 |
| FAX | `10` | 传真（fax）号码。 |
| CELL | `20` | 移动（蜂窝）号码。 |
| PAGER | `40` | 呼叫器号码。 |
| BBS | `80` | 电子公告板服务号码。 |
| MODEM | `100` | 由调制解调器接听的号码。 |
| CAR | `200` | 车内电话的号码。 |
| ISDN | `400` | ISDN 号码。 |
| VIDEO | `800` | 用于视频通话的号码。 |
| PCS | `1000` | 个人通信服务（PCS）号码。 |
| MSG | `2000` | 带有短信服务的号码。 |
| RADIO | `4000` | 无线电话号码。 |
| MAIN | `8000` | 联系人的组织的主号码。 |
| ASSISTANT | `10000` | 联系人的助理号码。 |
| OTHER | `20000` | 其他类型均未描述的号码。 |

## 备注

此枚举支持位运算组合，因为一个号码通常同时属于多种类型，例如同时是移动号码且为首选号码。

使用[`TelephoneType`](../vcardtelephonenumber/telephonetype/)。它对应于 vCard TEL 属性的 TYPE 参数。

## 示例

[C#]

```csharp
// 首选的工作移动号码。
var type = VCardTelephoneType.CELL | VCardTelephoneType.WORK | VCardTelephoneType.PREF;
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


