---
title: Class AssociatedPerson
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.AssociatedPerson class. Represents a person associated with a contact such as a spouse partner or assistant
type: docs
weight: 18290
url: /net/aspose.email.personalinfo/associatedperson/
---
## AssociatedPerson class

Represents a person associated with a contact, such as a spouse, partner, or assistant.

```csharp
public class AssociatedPerson : IComparable<AssociatedPerson>, IEquatable<AssociatedPerson>
```

## Constructors

| Name | Description |
| --- | --- |
| [AssociatedPerson](associatedperson/)() | The default constructor. |

## Properties

| Name | Description |
| --- | --- |
| [Category](../../aspose.email.personalinfo/associatedperson/category/) { get; set; } | Gets or sets the category of this entry. |
| [Name](../../aspose.email.personalinfo/associatedperson/name/) { get; set; } | Gets or sets the name of the associated person. |
| [Prefered](../../aspose.email.personalinfo/associatedperson/prefered/) { get; set; } | Gets or sets a value which defines whether this entry is the preferred one of its category. |

## Methods

| Name | Description |
| --- | --- |
| virtual [CompareTo](../../aspose.email.personalinfo/associatedperson/compareto/)(AssociatedPerson) | Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object. |
| [Equals](../../aspose.email.personalinfo/associatedperson/equals/#equals)(AssociatedPerson) | Determines whether the specified Object is equal to the current Object. |
| override [Equals](../../aspose.email.personalinfo/associatedperson/equals/#equals_2)(object) | Determines whether the specified Object is equal to the current Object. |
| [Equals](../../aspose.email.personalinfo/associatedperson/equals/#equals_1)(AssociatedPerson, AssociatedPerson) | Determines whether the specified object instances are considered equal. |
| override [GetHashCode](../../aspose.email.personalinfo/associatedperson/gethashcode/#gethashcode)() | GetHashCode returns a hash function for this object. |
| virtual [GetHashCode](../../aspose.email.personalinfo/associatedperson/gethashcode/#gethashcode_1)(AssociatedPerson) | GetHashCode returns a hash function for specified object. |
| override [ToString](../../aspose.email.personalinfo/associatedperson/tostring/)() | Returns a string that represents the current object. |
| [operator ==](../../aspose.email.personalinfo/associatedperson/op_equality/) | Determines whether the specified objects are equal. |
| [operator !=](../../aspose.email.personalinfo/associatedperson/op_inequality/) | Determines whether the specified objects are not equal. |

## Remarks

This class stores information about people associated with a contact. Use [`Category`](./category/) to specify the relationship type (e.g., Spouse, Partner, Assistant) and [`Name`](./name/) to store the person's name.

Use [`AssociatedPersons`](../contact/associatedpersons/) to access the associated persons collection of a contact.

## Examples

[C#]

```csharp
var contact = new Contact();
contact.GivenName = "John";
contact.Surname = "Doe";

// Add spouse
var spouse = new AssociatedPerson();
spouse.Name = "Jane Doe";
spouse.Category = AssociatedPersonCategory.Spouse;
contact.AssociatedPersons.Add(spouse);

// Add assistant
var assistant = new AssociatedPerson();
assistant.Name = "Bob Smith";
assistant.Category = AssociatedPersonCategory.Assistant;
contact.AssociatedPersons.Add(assistant);
```

### See Also

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


