---
title: Class VCardDeliveryAddress
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardDeliveryAddress class. Represents the delivery address property of a vCard ADR split into its parts
type: docs
weight: 18570
url: /net/aspose.email.personalinfo.vcard/vcarddeliveryaddress/
---
## VCardDeliveryAddress class

Represents the delivery address property of a vCard (ADR), split into its parts.

```csharp
public sealed class VCardDeliveryAddress
```

## Constructors

| Name | Description |
| --- | --- |
| [VCardDeliveryAddress](vcarddeliveryaddress/)() | Initializes a new instance of the `VCardDeliveryAddress` class with all its parts unset. |

## Properties

| Name | Description |
| --- | --- |
| [AddressType](../../aspose.email.personalinfo.vcard/vcarddeliveryaddress/addresstype/) { get; set; } | Gets or sets the kind of the address. |
| [CountryName](../../aspose.email.personalinfo.vcard/vcarddeliveryaddress/countryname/) { get; set; } | Gets or sets the country of the address. |
| [ExtendedAddress](../../aspose.email.personalinfo.vcard/vcarddeliveryaddress/extendedaddress/) { get; set; } | Gets or sets the extended part of the address. |
| [Locality](../../aspose.email.personalinfo.vcard/vcarddeliveryaddress/locality/) { get; set; } | Gets or sets the city or town of the address. |
| [PoBox](../../aspose.email.personalinfo.vcard/vcarddeliveryaddress/pobox/) { get; set; } | Gets or sets the post office box of the address. |
| [PostalCode](../../aspose.email.personalinfo.vcard/vcarddeliveryaddress/postalcode/) { get; set; } | Gets or sets the postal code of the address. |
| [Region](../../aspose.email.personalinfo.vcard/vcarddeliveryaddress/region/) { get; set; } | Gets or sets the state, province or region of the address. |
| [Street](../../aspose.email.personalinfo.vcard/vcarddeliveryaddress/street/) { get; set; } | Gets or sets the street of the address. |

## Remarks

The addresses of a contact are held in [`DeliveryAddresses`](../vcardcontact/deliveryaddresses/). Set [`AddressType`](./addresstype/) to say what kind of address it is; the value may combine several kinds.

For the same address as a single block of text, ready to be printed on a label, see [`VCardLabel`](../vcardlabel/).

## Examples

[C#]

```csharp
var address = new VCardDeliveryAddress();
address.Street = "123 Main Street";
address.Locality = "New York";
address.Region = "NY";
address.PostalCode = "10001";
address.CountryName = "United States of America";
address.AddressType = VCardDeliveryAddressType.WORK | VCardDeliveryAddressType.POSTAL;
```

### See Also

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


