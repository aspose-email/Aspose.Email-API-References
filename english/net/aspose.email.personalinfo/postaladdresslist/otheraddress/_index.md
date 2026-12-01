---
title: PostalAddressList.OtherAddress
second_title: Aspose.Email for .NET API Reference
description: PostalAddressList property. Gets or sets the address of the contact that is neither a home nor a work address
type: docs
weight: 60
url: /net/aspose.email.personalinfo/postaladdresslist/otheraddress/
---
## PostalAddressList.OtherAddress property

Gets or sets the address of the contact that is neither a home nor a work address.

```csharp
public PostalAddress OtherAddress { get; set; }
```

### Property Value

The preferred entry in the [`Custom`](../../postaladdresscategory/custom/) category, or `null` when the contact has none.

## Remarks

Setting this property marks the assigned address as the preferred custom address and adds it to the list, so an entry that is already there is kept.

### See Also

* class [PostalAddress](../../postaladdress/)
* class [PostalAddressList](../)
* namespace [Aspose.Email.PersonalInfo](../../postaladdresslist/)
* assembly [Aspose.Email](../../../)


