---
title: Enum VCardVersion
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardVersion enum. Enumerates the versions of the vCard format
type: docs
weight: 18850
url: /net/aspose.email.personalinfo.vcard/vcardversion/
---
## VCardVersion enumeration

Enumerates the versions of the vCard format.

```csharp
public enum VCardVersion
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| V21 | `0` | vCard version 2.1, the default and the most widely supported version. |
| V30 | `1` | vCard version 3.0, as defined in RFC 2426. |
| V40 | `2` | vCard version 4.0, as defined in RFC 6350. |

## Remarks

The version decides which properties a vCard file may hold and how they are written. Pass it to [`VCardSaveOptions`](../vcardsaveoptions/vcardsaveoptions/) to choose the version a contact is saved in; loading detects the version from the file itself.

Version 2.1 is the most widely supported, while 4.0, defined in RFC 6350, is the most capable.

## Examples

[C#]

```csharp
contact.Save("john-doe.vcf", new VCardSaveOptions(VCardVersion.V30));
```

### See Also

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


