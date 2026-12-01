---
title: Class VCardTelephoneNumberCollection
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardTelephoneNumberCollection class. Represents a collection of VCardTelephoneNumber objects
type: docs
weight: 18790
url: /net/aspose.email.personalinfo.vcard/vcardtelephonenumbercollection/
---
## VCardTelephoneNumberCollection class

Represents a collection of [`VCardTelephoneNumber`](../vcardtelephonenumber/) objects.

```csharp
public sealed class VCardTelephoneNumberCollection : List<VCardTelephoneNumber>
```

## Constructors

| Name | Description |
| --- | --- |
| [VCardTelephoneNumberCollection](vcardtelephonenumbercollection/)() | The default constructor. |

## Remarks

The collection holds the telephone numbers of a single [`VCardContact`](../vcardcontact/).

It derives from List, so all list operations such as `Add`, `Remove`, `Count` and indexing are available.

## Examples

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");
foreach (VCardTelephoneNumber number in contact.TelephoneNumbers)
{
    Console.WriteLine(number.TelephoneNumber);
}
```

### See Also

* class [VCardTelephoneNumber](../vcardtelephonenumber/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


