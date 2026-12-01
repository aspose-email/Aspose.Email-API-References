---
title: CustomerEvent.CompareTo
second_title: Aspose.Email for .NET API Reference
description: CustomerEvent method. Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes follows or occurs in the same position in the sort order as the other object
type: docs
weight: 40
url: /net/aspose.email.personalinfo/customerevent/compareto/
---
## CustomerEvent.CompareTo method

Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.

```csharp
public virtual int CompareTo(CustomerEvent obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | CustomerEvent | An object to compare with this instance, or null. |

### Return Value

A value less than zero when this event is earlier than *obj*, zero when both fall on the same date, and a value greater than zero when this event is later or *obj* is `null`.

## Remarks

Only [`Date`](../date/) is taken into account, so two events of different categories that fall on the same date compare as equal.

### See Also

* class [CustomerEvent](../)
* namespace [Aspose.Email.PersonalInfo](../../customerevent/)
* assembly [Aspose.Email](../../../)


