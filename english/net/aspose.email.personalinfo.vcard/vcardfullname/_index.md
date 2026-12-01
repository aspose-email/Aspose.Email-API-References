---
title: Class VCardFullName
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardFullName class. Represents the structured name property of a vCard N the name of the contact split into its parts
type: docs
weight: 18640
url: /net/aspose.email.personalinfo.vcard/vcardfullname/
---
## VCardFullName class

Represents the structured name property of a vCard (N): the name of the contact split into its parts.

```csharp
public sealed class VCardFullName : VCardHeaderInfo
```

## Constructors

| Name | Description |
| --- | --- |
| [VCardFullName](vcardfullname/)() | Initializes a new instance of the `VCardFullName` class with all its parts unset. |

## Properties

| Name | Description |
| --- | --- |
| [FamilyName](../../aspose.email.personalinfo.vcard/vcardfullname/familyname/) { get; set; } | Gets or sets the family name of the contact. |
| [GivenName](../../aspose.email.personalinfo.vcard/vcardfullname/givenname/) { get; set; } | Gets or sets the given name of the contact. |
| [HonorificPostfixes](../../aspose.email.personalinfo.vcard/vcardfullname/honorificpostfixes/) { get; set; } | Gets or sets the honorific postfixes of the contact. |
| [HonorificPrefixes](../../aspose.email.personalinfo.vcard/vcardfullname/honorificprefixes/) { get; set; } | Gets or sets the honorific prefixes of the contact. |
| [MiddleName](../../aspose.email.personalinfo.vcard/vcardfullname/middlename/) { get; set; } | Gets or sets the middle name of the contact. |
| [Parameters](../../aspose.email.personalinfo.vcard/vcardheaderinfo/parameters/) { get; } | Gets the parameters of the property. |
| [ValueLocation](../../aspose.email.personalinfo.vcard/vcardheaderinfo/valuelocation/) { get; set; } | Gets or sets whether the value of the property is stored in the vCard or referenced from it. |

## Methods

| Name | Description |
| --- | --- |
| override [ToString](../../aspose.email.personalinfo.vcard/vcardfullname/tostring/)() | Returns a string that represents the current object. |

## Remarks

The name of a contact is held in [`FullName`](../vcardidentificationinfo/fullname/). For the same name as a single string, ready to be shown to a user, see [`DisplayName`](../vcardidentificationinfo/displayname/).

Every part is optional, so a vCard may carry a family name alone.

## Examples

[C#]

```csharp
var name = new VCardFullName();
name.HonorificPrefixes = "Dr.";
name.GivenName = "John";
name.MiddleName = "Michael";
name.FamilyName = "Doe";
name.HonorificPostfixes = "Jr.";
```

### See Also

* class [VCardHeaderInfo](../vcardheaderinfo/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


