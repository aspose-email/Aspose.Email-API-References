---
title: Class VCardDeliveryAddressCollection
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardDeliveryAddressCollection class. Represents a collection of VCardDeliveryAddress objects
type: docs
weight: 18580
url: /net/aspose.email.personalinfo.vcard/vcarddeliveryaddresscollection/
---
## VCardDeliveryAddressCollection class

Represents a collection of [`VCardDeliveryAddress`](../vcarddeliveryaddress/) objects.

```csharp
public sealed class VCardDeliveryAddressCollection : List<VCardDeliveryAddress>
```

## Constructors

| Name | Description |
| --- | --- |
| [VCardDeliveryAddressCollection](vcarddeliveryaddresscollection/)() | The default constructor. |

## Remarks

The collection holds the delivery addresses of a single [`VCardContact`](../vcardcontact/).

It derives from List, so all list operations such as `Add`, `Remove`, `Count` and indexing are available.

## Examples

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");
foreach (VCardDeliveryAddress address in contact.DeliveryAddresses)
{
    Console.WriteLine(address.Street);
}
```

### See Also

* class [VCardDeliveryAddress](../vcarddeliveryaddress/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


