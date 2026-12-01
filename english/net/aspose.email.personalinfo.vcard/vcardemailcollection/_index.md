---
title: Class VCardEmailCollection
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardEmailCollection class. Represents a collection of VCardEmail objects
type: docs
weight: 18610
url: /net/aspose.email.personalinfo.vcard/vcardemailcollection/
---
## VCardEmailCollection class

Represents a collection of [`VCardEmail`](../vcardemail/) objects.

```csharp
public sealed class VCardEmailCollection : List<VCardEmail>
```

## Constructors

| Name | Description |
| --- | --- |
| [VCardEmailCollection](vcardemailcollection/)() | The default constructor. |

## Remarks

The collection holds the email addresses of a single [`VCardContact`](../vcardcontact/).

It derives from List, so all list operations such as `Add`, `Remove`, `Count` and indexing are available.

## Examples

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");
foreach (VCardEmail email in contact.Emails)
{
    Console.WriteLine(email.EmailAddress);
}
```

### See Also

* class [VCardEmail](../vcardemail/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


