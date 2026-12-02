---
title: Class ContactPhoto
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.ContactPhoto class. Represents a photo image associated with a contact
type: docs
weight: 18330
url: /net/aspose.email.personalinfo/contactphoto/
---
## ContactPhoto class

Represents a photo image associated with a contact.

```csharp
public class ContactPhoto
```

## Constructors

| Name | Description |
| --- | --- |
| [ContactPhoto](contactphoto/)(byte[], MapiContactPhotoImageFormat) | Initializes a new instance of the `ContactPhoto` class with the specified image data and format. |

## Properties

| Name | Description |
| --- | --- |
| [Data](../../aspose.email.personalinfo/contactphoto/data/) { get; } | Gets an image data. |
| [Id](../../aspose.email.personalinfo/contactphoto/id/) { get; } | Gets the identification information of the object. |
| [PhotoImageFormat](../../aspose.email.personalinfo/contactphoto/photoimageformat/) { get; } | Gets a photo type. |

## Remarks

This class stores contact photo data as a byte array along with the image format information. Use [`Photo`](../contact/photo/) to assign a photo to a contact.

The supported image formats are defined by [`MapiContactPhotoImageFormat`](../../aspose.email.mapi/mapicontactphotoimageformat/), including JPEG, PNG, and other common image formats.

## Examples

[C#]

```csharp
var contact = new Contact();
contact.GivenName = "John";
contact.Surname = "Doe";

// Load photo from file
byte[] photoData = File.ReadAllBytes("photo.jpg");
var photo = new ContactPhoto(photoData, MapiContactPhotoImageFormat.Jpeg);

// Assign photo to contact
contact.Photo = photo;
```

### See Also

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


