---
title: PostalAddressList.WorkAddress
second_title: Aspose.Email for .NET API Reference
description: PostalAddressList property. Gets or sets the work address of the contact
type: docs
weight: 70
url: /net/aspose.email.personalinfo/postaladdresslist/workaddress/
---
## PostalAddressList.WorkAddress property

Gets or sets the work address of the contact.

```csharp
public PostalAddress WorkAddress { get; set; }
```

### Property Value

The preferred entry in the [`Work`](../../postaladdresscategory/work/) category, or `null` when the contact has none.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | The value assigned is `null`. |

## Remarks

Setting this property marks the assigned address as the preferred work address and adds it to the list, so an entry that is already there is kept.

### See Also

* class [PostalAddress](../../postaladdress/)
* class [PostalAddressList](../)
* namespace [Aspose.Email.PersonalInfo](../../postaladdresslist/)
* assembly [Aspose.Email](../../../)


