---
title: Class VCardLabel
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardLabel class. Represents the label property of a vCard LABEL a delivery address as formatted text ready to be printed on a mailing label
type: docs
weight: 18680
url: /net/aspose.email.personalinfo.vcard/vcardlabel/
---
## VCardLabel class

Represents the label property of a vCard (LABEL): a delivery address as formatted text, ready to be printed on a mailing label.

```csharp
public sealed class VCardLabel
```

## Properties

| Name | Description |
| --- | --- |
| [Address](../../aspose.email.personalinfo.vcard/vcardlabel/address/) { get; set; } | Gets or sets the delivery address as formatted text. |
| [AddressType](../../aspose.email.personalinfo.vcard/vcardlabel/addresstype/) { get; set; } | Gets or sets the kind of the address. |

## Remarks

The labels of a contact are held in [`Labels`](../vcardcontact/labels/). A label carries the same address as a [`VCardDeliveryAddress`](../vcarddeliveryaddress/), but as one block of text rather than split into its parts, so line breaks in [`Address`](./address/) are meaningful.

Give the label the same [`AddressType`](./addresstype/) as the delivery address it belongs to, so that a reader can pair the two.

### See Also

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


