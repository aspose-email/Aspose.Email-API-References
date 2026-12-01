---
title: InstantMessengerList.Item
second_title: Aspose.Email for .NET API Reference
description: InstantMessengerList property. Gets or sets the instant messenger address of the contact for the specified category
type: docs
weight: 70
url: /net/aspose.email.personalinfo/instantmessengerlist/item/
---
## InstantMessengerList indexer (1 of 2)

Gets or sets the instant messenger address of the contact for the specified category.

```csharp
public string this[InstantMessengerCategory category] { get; set; }
```

| Parameter | Description |
| --- | --- |
| category | The messaging service to read or write the address for. |

### Property Value

The address of the preferred entry in that category, or `null` when the contact has none.

## Remarks

Use this indexer for a service that has no convenience property of its own, including a custom one. Setting it adds a new preferred [`InstantMessengerAddress`](../../instantmessengeraddress/) of that category to the list.

## Examples

[C#]

```csharp
contact.InstantMessengers[new InstantMessengerCategory("Matrix")] = "@john_doe:matrix.org";
```

### See Also

* class [InstantMessengerCategory](../../instantmessengercategory/)
* class [InstantMessengerList](../)
* namespace [Aspose.Email.PersonalInfo](../../instantmessengerlist/)
* assembly [Aspose.Email](../../../)

---

## InstantMessengerList indexer (2 of 2)

Gets or sets the element at the specified index.

```csharp
public InstantMessengerAddress this[int index] { get; set; }
```

| Parameter | Description |
| --- | --- |
| index | The zero-based index of the element to get or set. |

### Return Value

The element at the specified index.

### See Also

* class [InstantMessengerAddress](../../instantmessengeraddress/)
* class [InstantMessengerList](../)
* namespace [Aspose.Email.PersonalInfo](../../instantmessengerlist/)
* assembly [Aspose.Email](../../../)


