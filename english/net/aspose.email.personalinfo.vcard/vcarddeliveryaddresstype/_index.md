---
title: Enum VCardDeliveryAddressType
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardDeliveryAddressType enum. Enumerates the kinds of delivery address a vCard may hold
type: docs
weight: 18590
url: /net/aspose.email.personalinfo.vcard/vcarddeliveryaddresstype/
---
## VCardDeliveryAddressType enumeration

Enumerates the kinds of delivery address a vCard may hold.

```csharp
[Flags]
public enum VCardDeliveryAddressType
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| None | `0` | No type is specified. |
| POSTAL | `1` | An address that post can be sent to. |
| PREF | `2` | The address to use before all the others. |
| DOM | `4` | An address within the country of the contact. |
| PARCEL | `8` | An address that parcels can be delivered to. |
| HOME | `10` | An address at the home of the contact. |
| WORK | `20` | An address at the workplace of the contact. |
| INTL | `40` | An address outside the country of the contact. |

## Remarks

This enumeration supports bitwise combinations, because one address is often of several kinds at once: a home address that is also the preferred postal one, for instance.

Use it with [`AddressType`](../vcarddeliveryaddress/addresstype/). It corresponds to the TYPE parameter of the vCard ADR property.

## Examples

[C#]

```csharp
// The preferred home postal address
var type = VCardDeliveryAddressType.HOME
    | VCardDeliveryAddressType.POSTAL
    | VCardDeliveryAddressType.PREF;
```

### See Also

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


