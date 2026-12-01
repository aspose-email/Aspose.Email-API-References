---
title: Class VCardGeo
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardGeo class. Represents the geographical position property of a vCard GEO the coordinates of the contact
type: docs
weight: 18650
url: /net/aspose.email.personalinfo.vcard/vcardgeo/
---
## VCardGeo class

Represents the geographical position property of a vCard (GEO): the coordinates of the contact.

```csharp
public sealed class VCardGeo
```

## Constructors

| Name | Description |
| --- | --- |
| [VCardGeo](vcardgeo/)() | Initializes a new instance of the `VCardGeo` class with both coordinates set to zero. |

## Properties

| Name | Description |
| --- | --- |
| [Latitude](../../aspose.email.personalinfo.vcard/vcardgeo/latitude/) { get; set; } | Gets or sets the latitude of the position. |
| [Longitude](../../aspose.email.personalinfo.vcard/vcardgeo/longitude/) { get; set; } | Gets or sets the longitude of the position. |

## Remarks

The position of a contact is held in [`Geo`](../vcardcontact/geo/). It usually points at the place the address of the contact describes.

## Examples

[C#]

```csharp
var geo = new VCardGeo();
geo.Latitude = 40.7128f;
geo.Longitude = -74.0060f;
```

### See Also

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


