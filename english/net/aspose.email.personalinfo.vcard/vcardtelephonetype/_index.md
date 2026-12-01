---
title: Enum VCardTelephoneType
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardTelephoneType enum. Enumerates the kinds of telephone number a vCard may hold
type: docs
weight: 18800
url: /net/aspose.email.personalinfo.vcard/vcardtelephonetype/
---
## VCardTelephoneType enumeration

Enumerates the kinds of telephone number a vCard may hold.

```csharp
[Flags]
public enum VCardTelephoneType
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| None | `0` | No type is specified. |
| VOICE | `1` | A number that takes voice calls. |
| PREF | `2` | The number to use before all the others. |
| WORK | `4` | A number at the workplace of the contact. |
| HOME | `8` | A number at the home of the contact. |
| FAX | `10` | A facsimile (fax) number. |
| CELL | `20` | A mobile (cellular) number. |
| PAGER | `40` | A pager number. |
| BBS | `80` | A bulletin board service number. |
| MODEM | `100` | A number answered by a modem. |
| CAR | `200` | A number of a telephone in a car. |
| ISDN | `400` | An ISDN number. |
| VIDEO | `800` | A number that takes video calls. |
| PCS | `1000` | A personal communication services (PCS) number. |
| MSG | `2000` | A number with a messaging service on it. |
| RADIO | `4000` | A radio telephone number. |
| MAIN | `8000` | The main number of the organization of the contact. |
| ASSISTANT | `10000` | The number of the assistant of the contact. |
| OTHER | `20000` | A number that none of the other types describes. |

## Remarks

This enumeration supports bitwise combinations, because one number is often of several kinds at once: a mobile number that is also the preferred one, for instance.

Use it with [`TelephoneType`](../vcardtelephonenumber/telephonetype/). It corresponds to the TYPE parameter of the vCard TEL property.

## Examples

[C#]

```csharp
// A work mobile number that is the preferred one
var type = VCardTelephoneType.CELL | VCardTelephoneType.WORK | VCardTelephoneType.PREF;
```

### See Also

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


