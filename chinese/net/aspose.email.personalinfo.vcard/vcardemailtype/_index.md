---
title: "枚举 VCardEmailType"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardEmailType 枚举。枚举 vCard 可能包含的电子邮件地址类型"
type: docs
weight: 18620
url: /zh/net/aspose.email.personalinfo.vcard/vcardemailtype/
---
## VCardEmailType enumeration

枚举 vCard 可能包含的电子邮件地址类型。

```csharp
[Flags]
public enum VCardEmailType
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 未指定类型。 |
| INTERNET | `1` | 普通的互联网电子邮件地址。 |
| PREF | `2` | 优先使用的地址。 |
| AOL | `4` | 美国在线（America Online）地址。 |
| ATTMAIL | `8` | AT&amp;T 邮件地址。 |
| CIS | `10` | CompuServe 信息服务地址。 |
| EWORLD | `20` | eWorld 地址。 |
| IBMMAIL | `40` | IBM 邮件地址。 |
| MCIMAIL | `80` | MCI 邮件地址。 |
| POWERSHARE | `100` | PowerShare 地址。 |
| PRODIGY | `200` | Prodigy 信息服务地址。 |
| TLX | `400` | 电传号码。 |
| X400 | `800` | X.400 服务地址。 |
| IM | `1000` | 即时通讯地址。 |
| APPLELINK | `2000` | AppleLink 地址。 |

## 备注

此枚举支持按位组合，因此一个地址可以同时标记为互联网地址和首选地址。

与[`EmailType`](../vcardemail/emailtype/)一起使用。它对应 vCard EMAIL 属性的 TYPE 参数。大多数值命名自 1990 年代的在线服务，并为旧文件保留；INTERNET 是当前使用的。

## 示例

[C#]

```csharp
// 首选的互联网地址
var type = VCardEmailType.INTERNET | VCardEmailType.PREF;
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


