---
title: Class VCardPhoto
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardPhoto class. Represents the photo property of a vCard a photograph of the contact or the logo of their organization
type: docs
weight: 18720
url: /net/aspose.email.personalinfo.vcard/vcardphoto/
---
## VCardPhoto class

Represents the photo property of a vCard: a photograph of the contact, or the logo of their organization.

```csharp
public sealed class VCardPhoto
```

## Constructors

| Name | Description |
| --- | --- |
| [VCardPhoto](vcardphoto/)() | Initializes a new instance of the `VCardPhoto` class with no image. |

## Properties

| Name | Description |
| --- | --- |
| [Data](../../aspose.email.personalinfo.vcard/vcardphoto/data/) { get; set; } | Gets or sets the image data embedded in the vCard. |
| [PhotoType](../../aspose.email.personalinfo.vcard/vcardphoto/phototype/) { get; set; } | Gets or sets the image format of the photo. |
| [Uri](../../aspose.email.personalinfo.vcard/vcardphoto/uri/) { get; set; } | Gets or sets the address the image is stored at. |
| [ValueLocation](../../aspose.email.personalinfo.vcard/vcardphoto/valuelocation/) { get; set; } | Gets or sets whether the image is stored in the vCard or referenced from it. |

## Remarks

The photo of a contact is held in [`Photo`](../vcardidentificationinfo/photo/) and the logo of its organization in [`Logo`](../vcardorganization/logo/).

The image is either embedded in the vCard, in which case it is in [`Data`](./data/), or left outside it and pointed at by [`Uri`](./uri/). [`ValueLocation`](./valuelocation/) says which of the two applies.

## Examples

[C#]

```csharp
var photo = new VCardPhoto();
photo.PhotoType = VCardPhotoType.JPEG;
photo.ValueLocation = VCardValueLocation.INLINE;
photo.Data = File.ReadAllBytes("john-doe.jpg");
```

### See Also

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


