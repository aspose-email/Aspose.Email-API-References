---
title: Class CustomerEvent
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.CustomerEvent class. Represents a personal event of a contact such as a birthday or a wedding anniversary
type: docs
weight: 18340
url: /net/aspose.email.personalinfo/customerevent/
---
## CustomerEvent class

Represents a personal event of a contact, such as a birthday or a wedding anniversary.

```csharp
public class CustomerEvent : IComparable<CustomerEvent>, IEquatable<CustomerEvent>
```

## Constructors

| Name | Description |
| --- | --- |
| [CustomerEvent](customerevent/)() | The default constructor. |

## Properties

| Name | Description |
| --- | --- |
| [Category](../../aspose.email.personalinfo/customerevent/category/) { get; set; } | Gets or sets the category of the event. |
| [Date](../../aspose.email.personalinfo/customerevent/date/) { get; set; } | Gets or sets a date and time for an event. |

## Methods

| Name | Description |
| --- | --- |
| virtual [CompareTo](../../aspose.email.personalinfo/customerevent/compareto/)(CustomerEvent) | Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object. |
| [Equals](../../aspose.email.personalinfo/customerevent/equals/#equals)(CustomerEvent) | Determines whether the specified event is equal to the current one. |
| override [Equals](../../aspose.email.personalinfo/customerevent/equals/#equals_2)(object) | Determines whether the specified object is equal to the current object. |
| [Equals](../../aspose.email.personalinfo/customerevent/equals/#equals_1)(CustomerEvent, CustomerEvent) | Determines whether the specified events are considered equal. |
| override [GetHashCode](../../aspose.email.personalinfo/customerevent/gethashcode/#gethashcode)() | Returns a hash code for this object. |
| [GetHashCode](../../aspose.email.personalinfo/customerevent/gethashcode/#gethashcode_1)(CustomerEvent) | Returns a hash code for the specified event. |
| override [ToString](../../aspose.email.personalinfo/customerevent/tostring/)() | Returns a string that represents the current object. |
| [operator ==](../../aspose.email.personalinfo/customerevent/op_equality/) | Determines whether the specified events are equal. |
| [operator !=](../../aspose.email.personalinfo/customerevent/op_inequality/) | Determines whether the specified events are not equal. |

## Remarks

An event pairs a date with an [`EventCategory`](../eventcategory/) that says what the date stands for. The events of a contact are kept in [`Events`](../contact/events/), which also exposes the birthday and the wedding anniversary directly.

Events are compared and sorted by their date, so a list of them can be ordered chronologically.

## Examples

[C#]

```csharp
var contact = new Contact();

contact.Events.Add(new CustomerEvent
{
    Category = EventCategory.Birthday,
    Date = new DateTime(1980, 5, 17)
});

contact.Events.Add(new CustomerEvent
{
    Category = new EventCategory("Graduation"),
    Date = new DateTime(2003, 6, 20)
});
```

### See Also

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


