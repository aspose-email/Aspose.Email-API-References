---
title: Enum VCardEmailType
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardEmailType enum. Enumerates the kinds of email address a vCard may hold
type: docs
weight: 18620
url: /net/aspose.email.personalinfo.vcard/vcardemailtype/
---
## VCardEmailType enumeration

Enumerates the kinds of email address a vCard may hold.

```csharp
[Flags]
public enum VCardEmailType
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| None | `0` | No type is specified. |
| INTERNET | `1` | An ordinary internet email address. |
| PREF | `2` | The address to use before all the others. |
| AOL | `4` | An America Online address. |
| ATTMAIL | `8` | An AT&amp;T Mail address. |
| CIS | `10` | A CompuServe Information Service address. |
| EWORLD | `20` | An eWorld address. |
| IBMMAIL | `40` | An IBM Mail address. |
| MCIMAIL | `80` | An MCI Mail address. |
| POWERSHARE | `100` | A PowerShare address. |
| PRODIGY | `200` | A Prodigy Information Service address. |
| TLX | `400` | A telex number. |
| X400 | `800` | An X.400 service address. |
| IM | `1000` | An instant messaging address. |
| APPLELINK | `2000` | An AppleLink address. |

## Remarks

This enumeration supports bitwise combinations, so an address can be marked both as an internet one and as the preferred one.

Use it with [`EmailType`](../vcardemail/emailtype/). It corresponds to the TYPE parameter of the vCard EMAIL property. Most of the values name the online services of the 1990s and are kept for the sake of old files; INTERNET is the one in use today.

## Examples

[C#]

```csharp
// The preferred internet address
var type = VCardEmailType.INTERNET | VCardEmailType.PREF;
```

### See Also

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


