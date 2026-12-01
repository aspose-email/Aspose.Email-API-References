---
title: Class VCardLabelCollection
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardLabelCollection class. Represents a collection of VCardLabel objects
type: docs
weight: 18690
url: /net/aspose.email.personalinfo.vcard/vcardlabelcollection/
---
## VCardLabelCollection class

Represents a collection of [`VCardLabel`](../vcardlabel/) objects.

```csharp
public sealed class VCardLabelCollection : List<VCardLabel>
```

## Constructors

| Name | Description |
| --- | --- |
| [VCardLabelCollection](vcardlabelcollection/)() | The default constructor. |

## Remarks

The collection holds the formatted delivery addresses of a single [`VCardContact`](../vcardcontact/).

It derives from List, so all list operations such as `Add`, `Remove`, `Count` and indexing are available.

## Examples

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");
foreach (VCardLabel label in contact.Labels)
{
    Console.WriteLine(label.Address);
}
```

### See Also

* class [VCardLabel](../vcardlabel/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


