---
title: Class VCardUrlCollection
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardUrlCollection class. Represents a collection of VCardUrl objects
type: docs
weight: 18820
url: /net/aspose.email.personalinfo.vcard/vcardurlcollection/
---
## VCardUrlCollection class

Represents a collection of [`VCardUrl`](../vcardurl/) objects.

```csharp
public sealed class VCardUrlCollection : List<VCardUrl>
```

## Constructors

| Name | Description |
| --- | --- |
| [VCardUrlCollection](vcardurlcollection/)() | The default constructor. |

## Remarks

The collection holds the website addresses of a single [`VCardContact`](../vcardcontact/).

It derives from List, so all list operations such as `Add`, `Remove`, `Count` and indexing are available.

## Examples

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");
foreach (VCardUrl url in contact.ExplanatoryInfo.Urls)
{
    Console.WriteLine(url.Url);
}
```

### See Also

* class [VCardUrl](../vcardurl/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


