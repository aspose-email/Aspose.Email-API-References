---
title: Class EventCategory
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.EventCategory class. Represents a category for a personal event of a contact such as Birthday Anniversary or Custom
type: docs
weight: 18380
url: /net/aspose.email.personalinfo/eventcategory/
---
## EventCategory class

Represents a category for a personal event of a contact, such as Birthday, Anniversary, or Custom.

```csharp
public class EventCategory : IEquatable<EventCategory>
```

## Constructors

| Name | Description |
| --- | --- |
| [EventCategory](eventcategory/)(string) | Initializes a new instance of the `EventCategory` class with the 'Custom' category and the specified description. |

## Properties

| Name | Description |
| --- | --- |
| static [Anniversary](../../aspose.email.personalinfo/eventcategory/anniversary/) { get; } | Gets the category of the wedding anniversary of the contact. |
| static [Birthday](../../aspose.email.personalinfo/eventcategory/birthday/) { get; } | Gets the category of the birthday of the contact. |
| static [Custom](../../aspose.email.personalinfo/eventcategory/custom/) { get; } | Gets the 'Custom' category with an empty description. |
| [Description](../../aspose.email.personalinfo/eventcategory/description/) { get; } | Gets the description for the 'Custom' category of an event. |
| [Value](../../aspose.email.personalinfo/eventcategory/value/) { get; } | Gets the category of an event. |

## Methods

| Name | Description |
| --- | --- |
| virtual [Equals](../../aspose.email.personalinfo/eventcategory/equals/#equals)(EventCategory) | Determines whether the specified category is equal to the current one. |
| override [Equals](../../aspose.email.personalinfo/eventcategory/equals/#equals_1)(object) | Determines whether the specified object is equal to the current object. |
| override [GetHashCode](../../aspose.email.personalinfo/eventcategory/gethashcode/)() | Returns a hash code for this object. |
| override [ToString](../../aspose.email.personalinfo/eventcategory/tostring/)() | Returns a string that represents the current object. |
| [operator ==](../../aspose.email.personalinfo/eventcategory/op_equality/) | Determines whether the specified categories are equal. |
| [operator !=](../../aspose.email.personalinfo/eventcategory/op_inequality/) | Determines whether the specified categories are not equal. |

## Fields

| Name | Description |
| --- | --- |
| const [AnniversaryValue](../../aspose.email.personalinfo/eventcategory/anniversaryvalue/) | The string value for the 'Anniversary' category. |
| const [BirthdayValue](../../aspose.email.personalinfo/eventcategory/birthdayvalue/) | The string value for the 'Birthday' category. |
| const [CustomValue](../../aspose.email.personalinfo/eventcategory/customvalue/) | The string value for the 'Custom' category. |

## Remarks

This class provides predefined category values (Birthday, Anniversary) and supports custom categories through the constructor. Use the [`Category`](../customerevent/category/) property to specify the category of an event in a contact.

The events of a contact are kept in [`Events`](../contact/events/), which also exposes the birthday and the wedding anniversary directly.

## Examples

[C#]

```csharp
var contact = new Contact();

// Add the birthday of the contact
contact.Events.Add(new CustomerEvent
{
    Category = EventCategory.Birthday,
    Date = new DateTime(1980, 5, 17)
});

// Add an event of a custom kind
contact.Events.Add(new CustomerEvent
{
    Category = new EventCategory("First working day"),
    Date = new DateTime(2015, 9, 1)
});
```

### See Also

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


