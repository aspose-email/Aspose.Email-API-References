---
title: Class VCardUrl
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardUrl class. Represents the URL property of a vCard an address of a website that belongs to the contact
type: docs
weight: 18810
url: /net/aspose.email.personalinfo.vcard/vcardurl/
---
## VCardUrl class

Represents the URL property of a vCard: an address of a website that belongs to the contact.

```csharp
public sealed class VCardUrl
```

## Constructors

| Name | Description |
| --- | --- |
| [VCardUrl](vcardurl/)() | Initializes a new instance of the `VCardUrl` class with no type and no address. |

## Properties

| Name | Description |
| --- | --- |
| [Url](../../aspose.email.personalinfo.vcard/vcardurl/url/) { get; set; } | Gets or sets the address of the website. |
| [UrlType](../../aspose.email.personalinfo.vcard/vcardurl/urltype/) { get; set; } | Gets or sets the kind of website the address points at. |

## Remarks

The URLs of a contact are held in [`Urls`](../vcardexplanatoryinfo/urls/). Set [`UrlType`](./urltype/) to say what kind of site the address points at.

## Examples

[C#]

```csharp
var url = new VCardUrl();
url.Url = "https://www.company.com";
url.UrlType = VCardUrlType.WORK;
```

### See Also

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


