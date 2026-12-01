---
title: Class VCardSaveOptions
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardSaveOptions class. Represents options for saving a contact to a vCard VCF file
type: docs
weight: 18740
url: /net/aspose.email.personalinfo.vcard/vcardsaveoptions/
---
## VCardSaveOptions class

Represents options for saving a contact to a vCard (VCF) file.

```csharp
public sealed class VCardSaveOptions : ContactSaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [VCardSaveOptions](vcardsaveoptions/#constructor)() | Initializes a new instance of the `VCardSaveOptions` class with the default settings. |
| [VCardSaveOptions](vcardsaveoptions/#constructor_1)(VCardVersion) | Initializes a new instance of the `VCardSaveOptions` class for the specified version, with the extended properties enabled. |
| [VCardSaveOptions](vcardsaveoptions/#constructor_2)(VCardVersion, bool) | Initializes a new instance of the `VCardSaveOptions` class for the specified version. |

## Properties

| Name | Description |
| --- | --- |
| static [Default](../../aspose.email.personalinfo.vcard/vcardsaveoptions/default/) { get; } | Gets a new instance of the default save options: vCard version 2.1 with the extended properties enabled. |
| [PreferredTextEncoding](../../aspose.email.personalinfo.vcard/vcardsaveoptions/preferredtextencoding/) { get; set; } | Gets or sets the encoding the contact is written in. |
| [ProductId](../../aspose.email.mapi/contactsaveoptions/productid/) { get; set; } | Gets or sets the identifier of the product that created the vCard, written to its `PRODID` property. |
| [SaveFormat](../../aspose.email.mapi/contactsaveoptions/saveformat/) { get; } | Gets the format this options object saves to. |
| [UseExtensions](../../aspose.email.personalinfo.vcard/vcardsaveoptions/useextensions/) { get; set; } | Gets or sets a value indicating whether the extended properties can be used. |
| [Version](../../aspose.email.mapi/contactsaveoptions/version/) { get; set; } | Gets or sets the vCard version to write. Used only when the contact is saved to vCard. |

## Remarks

The options decide which version of the format is written and whether the non-standard extended properties are included. Pass an instance to [`Save`](../../aspose.email.personalinfo/contact/save/) or to one of the `Save` methods of [`VCardContact`](../vcardcontact/).

Use [`Default`](./default/) for the usual settings: version 2.1 with the extended properties enabled.

## Examples

[C#]

```csharp
// Save as vCard 3.0 without the extended properties
var saveOptions = new VCardSaveOptions(VCardVersion.V30, false);
contact.Save("john-doe.vcf", saveOptions);
```

### See Also

* class [ContactSaveOptions](../../aspose.email.mapi/contactsaveoptions/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


