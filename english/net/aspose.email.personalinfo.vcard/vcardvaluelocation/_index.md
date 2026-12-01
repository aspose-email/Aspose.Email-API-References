---
title: Enum VCardValueLocation
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardValueLocation enum. Enumerates the ways the value of a vCard property can be stored in the file itself or as a reference to it
type: docs
weight: 18840
url: /net/aspose.email.personalinfo.vcard/vcardvaluelocation/
---
## VCardValueLocation enumeration

Enumerates the ways the value of a vCard property can be stored: in the file itself or as a reference to it.

```csharp
public enum VCardValueLocation
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| INLINE | `0` | The value is stored in the vCard itself, which is the default. |
| URL | `1` | The value is a URL that points at the data. |
| CID | `2` | The value is a content identifier that refers to a MIME part of the message the vCard came with. |
| URI | `3` | The value is a URI that points at the data; this is the form vCard 4.0 uses. |

## Remarks

This corresponds to the VALUE parameter of a vCard property. It matters for the properties that carry binary data, such as [`VCardPhoto`](../vcardphoto/) and [`VCardSound`](../vcardsound/), where the data may be embedded in the file or left outside it and pointed at by an address.

### See Also

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


