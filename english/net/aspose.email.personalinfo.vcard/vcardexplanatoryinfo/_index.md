---
title: Class VCardExplanatoryInfo
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardExplanatoryInfo class. Represents the explanatory properties of a vCard the notes and categories that describe the contact the websites and sound that belong to it and the bookkeeping details of the vCard itself
type: docs
weight: 18630
url: /net/aspose.email.personalinfo.vcard/vcardexplanatoryinfo/
---
## VCardExplanatoryInfo class

Represents the explanatory properties of a vCard: the notes and categories that describe the contact, the websites and sound that belong to it, and the bookkeeping details of the vCard itself.

```csharp
public sealed class VCardExplanatoryInfo
```

## Constructors

| Name | Description |
| --- | --- |
| [VCardExplanatoryInfo](vcardexplanatoryinfo/)() | Initializes a new instance of the `VCardExplanatoryInfo` class with empty category and URL collections. |

## Properties

| Name | Description |
| --- | --- |
| [Categories](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/categories/) { get; set; } | Gets the categories the contact belongs to. |
| [FbUrl](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/fburl/) { get; set; } | Gets or sets the address from which the free/busy information of the contact can be read. |
| [Note](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/note/) { get; set; } | Gets or sets free-text remarks about the contact. |
| [ProdId](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/prodid/) { get; set; } | Gets or sets the identifier of the product that created the vCard. |
| [Revision](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/revision/) { get; set; } | Gets or sets the time the vCard was last revised. |
| [SortString](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/sortstring/) { get; set; } | Gets or sets the string to sort the contact by. |
| [Sound](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/sound/) { get; set; } | Gets or sets the sound of the vCard, which usually holds the pronunciation of the name of the contact. |
| [Uid](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/uid/) { get; set; } | Gets or sets the globally unique identifier of the contact. |
| [Urls](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/urls/) { get; set; } | Gets the addresses of the websites of the contact. |
| [Version](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/version/) { get; } | Gets the version of the vCard format the contact was read from. |

## Remarks

This group is reached through [`ExplanatoryInfo`](../vcardcontact/explanatoryinfo/). It gathers the vCard properties CATEGORIES, NOTE, PRODID, REV, SORT-STRING, SOUND, UID, FBURL, URL and VERSION.

## Examples

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");

Console.WriteLine(contact.ExplanatoryInfo.Version);
Console.WriteLine(contact.ExplanatoryInfo.Note);
```

### See Also

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


