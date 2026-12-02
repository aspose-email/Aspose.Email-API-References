---
title: Class EventList
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.EventList class. A collection of CustomerEvent objects for a contact
type: docs
weight: 18390
url: /net/aspose.email.personalinfo/eventlist/
---
## EventList class

A collection of [`CustomerEvent`](../customerevent/) objects for a contact.

```csharp
public class EventList : IList<CustomerEvent>
```

## Constructors

| Name | Description |
| --- | --- |
| [EventList](eventlist/)() | The default constructor. |

## Properties

| Name | Description |
| --- | --- |
| [Anniversary](../../aspose.email.personalinfo/eventlist/anniversary/) { get; set; } | Gets or sets the wedding anniversary of the contact. |
| [Birthday](../../aspose.email.personalinfo/eventlist/birthday/) { get; set; } | Gets or sets the birthday of the contact. |
| [Count](../../aspose.email.personalinfo/eventlist/count/) { get; } | Gets the number of elements contained in the ICollection. |
| [IsReadOnly](../../aspose.email.personalinfo/eventlist/isreadonly/) { get; } | Gets a value indicating whether the list is read-only. |
| [Item](../../aspose.email.personalinfo/eventlist/item/) { get; set; } | Gets or sets the element at the specified index. |

## Methods

| Name | Description |
| --- | --- |
| [Add](../../aspose.email.personalinfo/eventlist/add/)(CustomerEvent) | Adds an event to the end of the list. |
| [Clear](../../aspose.email.personalinfo/eventlist/clear/)() | Removes all items from the list. |
| [Contains](../../aspose.email.personalinfo/eventlist/contains/)(CustomerEvent) | Determines whether the list contains a specific value. |
| [CopyTo](../../aspose.email.personalinfo/eventlist/copyto/)(CustomerEvent[], int) | Copies the elements to an array, starting at a particular array index. |
| [GetEnumerator](../../aspose.email.personalinfo/eventlist/getenumerator/)() | Returns an enumerator that iterates through a collection. |
| [IndexOf](../../aspose.email.personalinfo/eventlist/indexof/)(CustomerEvent) | Determines the index of a specific item in the list. |
| [Insert](../../aspose.email.personalinfo/eventlist/insert/)(int, CustomerEvent) | Inserts an item to the list at the specified index. |
| [Remove](../../aspose.email.personalinfo/eventlist/remove/)(CustomerEvent) | Removes the first occurrence of a specific event from the list. |
| [RemoveAt](../../aspose.email.personalinfo/eventlist/removeat/)(int) | Removes the list item at the specified index. |

## Remarks

This class provides a strongly-typed list of personal events with convenience properties for the two most common ones, [`Birthday`](./birthday/) and [`Anniversary`](./anniversary/). Any other kind of event is added as a [`CustomerEvent`](../customerevent/) with a category of its own.

Use [`Events`](../contact/events/) to access the events of a contact.

## Examples

[C#]

```csharp
var contact = new Contact();

// Set the birthday and the wedding anniversary
contact.Events.Birthday = new DateTime(1980, 5, 17);
contact.Events.Anniversary = new DateTime(2005, 8, 2);

// Add an event of a custom kind
contact.Events.Add(new CustomerEvent
{
    Category = new EventCategory("Graduation"),
    Date = new DateTime(2003, 6, 20)
});
```

### See Also

* class [CustomerEvent](../customerevent/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


