---
title: Class VCardIdentificationInfo
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardIdentificationInfo class. Represents the identification properties of a vCard the names of the contact their nickname their photograph and the dates personal to them
type: docs
weight: 18670
url: /net/aspose.email.personalinfo.vcard/vcardidentificationinfo/
---
## VCardIdentificationInfo class

Represents the identification properties of a vCard: the names of the contact, their nickname, their photograph and the dates personal to them.

```csharp
public sealed class VCardIdentificationInfo
```

## Constructors

| Name | Description |
| --- | --- |
| [VCardIdentificationInfo](vcardidentificationinfo/)() | Initializes a new instance of the `VCardIdentificationInfo` class with no name and no photo. |

## Properties

| Name | Description |
| --- | --- |
| [Anniversary](../../aspose.email.personalinfo.vcard/vcardidentificationinfo/anniversary/) { get; set; } | Gets or sets the anniversary of the contact. |
| [Birthday](../../aspose.email.personalinfo.vcard/vcardidentificationinfo/birthday/) { get; set; } | Gets or sets the birthday of the contact. |
| [DisplayName](../../aspose.email.personalinfo.vcard/vcardidentificationinfo/displayname/) { get; set; } | Gets or sets the display name of the contact. |
| [FullName](../../aspose.email.personalinfo.vcard/vcardidentificationinfo/fullname/) { get; set; } | Gets or sets the structured name of the contact. |
| [Gender](../../aspose.email.personalinfo.vcard/vcardidentificationinfo/gender/) { get; set; } | Gets or sets the gender of the contact. |
| [Nickname](../../aspose.email.personalinfo.vcard/vcardidentificationinfo/nickname/) { get; set; } | Gets or sets the nickname of the contact. |
| [Photo](../../aspose.email.personalinfo.vcard/vcardidentificationinfo/photo/) { get; set; } | Gets or sets the photograph of the contact. |

## Remarks

This group is reached through [`IdentificationInfo`](../vcardcontact/identificationinfo/). It gathers the vCard properties N, FN, NICKNAME, BDAY, ANNIVERSARY, PHOTO and GENDER.

## Examples

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");

Console.WriteLine(contact.IdentificationInfo.DisplayName);
Console.WriteLine(contact.IdentificationInfo.FullName.FamilyName);
Console.WriteLine(contact.IdentificationInfo.Birthday.ToShortDateString());
```

### See Also

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


