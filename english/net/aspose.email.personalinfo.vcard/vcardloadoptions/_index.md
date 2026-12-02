---
title: Class VCardLoadOptions
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardLoadOptions class. Represents additional options for loading a VCardContact
type: docs
weight: 18700
url: /net/aspose.email.personalinfo.vcard/vcardloadoptions/
---
## VCardLoadOptions class

Represents additional options for loading a [`VCardContact`](../vcardcontact/).

```csharp
public class VCardLoadOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [VCardLoadOptions](vcardloadoptions/)() | The default constructor. |

## Remarks

Pass an instance of this class to one of the `Load` methods of [`VCardContact`](../vcardcontact/). At present the only setting is PreferredEncoding, which is needed for files that hold non-ASCII text without saying which encoding they use.

## Examples

[C#]

```csharp
var loadOptions = new VCardLoadOptions();
loadOptions.PreferredEncoding = Encoding.UTF8;

var contact = VCardContact.Load("john-doe.vcf", loadOptions);
```

### See Also

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


