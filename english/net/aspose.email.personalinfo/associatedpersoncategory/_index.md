---
title: Class AssociatedPersonCategory
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.AssociatedPersonCategory class. Represents the relationship of a person associated with a contact such as Spouse Manager or Custom
type: docs
weight: 18300
url: /net/aspose.email.personalinfo/associatedpersoncategory/
---
## AssociatedPersonCategory class

Represents the relationship of a person associated with a contact, such as Spouse, Manager, or Custom.

```csharp
public class AssociatedPersonCategory : IEquatable<AssociatedPersonCategory>
```

## Constructors

| Name | Description |
| --- | --- |
| [AssociatedPersonCategory](associatedpersoncategory/)(string) | Initializes a new instance of the `AssociatedPersonCategory` class with the 'Custom' category and the specified description. |

## Properties

| Name | Description |
| --- | --- |
| static [Assistant](../../aspose.email.personalinfo/associatedpersoncategory/assistant/) { get; } | Gets the category of the assistant of the contact. |
| static [Brother](../../aspose.email.personalinfo/associatedpersoncategory/brother/) { get; } | Gets the category of a brother of the contact. |
| static [Child](../../aspose.email.personalinfo/associatedpersoncategory/child/) { get; } | Gets the category of a child of the contact. |
| static [Custom](../../aspose.email.personalinfo/associatedpersoncategory/custom/) { get; } | Gets the 'Custom' category with an empty description. |
| static [DomesticPartner](../../aspose.email.personalinfo/associatedpersoncategory/domesticpartner/) { get; } | Gets the category of the domestic partner of the contact. |
| static [Father](../../aspose.email.personalinfo/associatedpersoncategory/father/) { get; } | Gets the category of the father of the contact. |
| static [Friend](../../aspose.email.personalinfo/associatedpersoncategory/friend/) { get; } | Gets the category of a friend of the contact. |
| static [Manager](../../aspose.email.personalinfo/associatedpersoncategory/manager/) { get; } | Gets the category of the manager of the contact. |
| static [Mother](../../aspose.email.personalinfo/associatedpersoncategory/mother/) { get; } | Gets the category of the mother of the contact. |
| static [Parent](../../aspose.email.personalinfo/associatedpersoncategory/parent/) { get; } | Gets the category of a parent of the contact. |
| static [Partner](../../aspose.email.personalinfo/associatedpersoncategory/partner/) { get; } | Gets the category of a business partner of the contact. |
| static [ReferredBy](../../aspose.email.personalinfo/associatedpersoncategory/referredby/) { get; } | Gets the category of the person who referred the contact. |
| static [Relative](../../aspose.email.personalinfo/associatedpersoncategory/relative/) { get; } | Gets the category of a relative of the contact. |
| static [Sister](../../aspose.email.personalinfo/associatedpersoncategory/sister/) { get; } | Gets the category of a sister of the contact. |
| static [Spouse](../../aspose.email.personalinfo/associatedpersoncategory/spouse/) { get; } | Gets the category of the spouse of the contact. |
| [Description](../../aspose.email.personalinfo/associatedpersoncategory/description/) { get; } | Gets the description for the 'Custom' category of a person. |
| [Value](../../aspose.email.personalinfo/associatedpersoncategory/value/) { get; } | Gets the category of an associated person. |

## Methods

| Name | Description |
| --- | --- |
| virtual [Equals](../../aspose.email.personalinfo/associatedpersoncategory/equals/#equals)(AssociatedPersonCategory) | Determines whether the specified category is equal to the current one. |
| override [Equals](../../aspose.email.personalinfo/associatedpersoncategory/equals/#equals_1)(object) | Determines whether the specified object is equal to the current object. |
| override [GetHashCode](../../aspose.email.personalinfo/associatedpersoncategory/gethashcode/)() | Returns a hash code for this object. |
| override [ToString](../../aspose.email.personalinfo/associatedpersoncategory/tostring/)() | Returns a string that represents the current object. |
| [operator ==](../../aspose.email.personalinfo/associatedpersoncategory/op_equality/) | Determines whether the specified categories are equal. |
| [operator !=](../../aspose.email.personalinfo/associatedpersoncategory/op_inequality/) | Determines whether the specified categories are not equal. |

## Fields

| Name | Description |
| --- | --- |
| const [AssistantValue](../../aspose.email.personalinfo/associatedpersoncategory/assistantvalue/) | The string value for the 'Assistant' category. |
| const [BrotherValue](../../aspose.email.personalinfo/associatedpersoncategory/brothervalue/) | The string value for the 'Brother' category. |
| const [ChildValue](../../aspose.email.personalinfo/associatedpersoncategory/childvalue/) | The string value for the 'Child' category. |
| const [CustomValue](../../aspose.email.personalinfo/associatedpersoncategory/customvalue/) | The string value for the 'Custom' category. |
| const [DomesticPartnerValue](../../aspose.email.personalinfo/associatedpersoncategory/domesticpartnervalue/) | The string value for the 'DomesticPartner' category. |
| const [FatherValue](../../aspose.email.personalinfo/associatedpersoncategory/fathervalue/) | The string value for the 'Father' category. |
| const [FriendValue](../../aspose.email.personalinfo/associatedpersoncategory/friendvalue/) | The string value for the 'Friend' category. |
| const [ManagerValue](../../aspose.email.personalinfo/associatedpersoncategory/managervalue/) | The string value for the 'Manager' category. |
| const [MotherValue](../../aspose.email.personalinfo/associatedpersoncategory/mothervalue/) | The string value for the 'Mother' category. |
| const [ParentValue](../../aspose.email.personalinfo/associatedpersoncategory/parentvalue/) | The string value for the 'Parent' category. |
| const [PartnerValue](../../aspose.email.personalinfo/associatedpersoncategory/partnervalue/) | The string value for the 'Partner' category. |
| const [ReferredByValue](../../aspose.email.personalinfo/associatedpersoncategory/referredbyvalue/) | The string value for the 'ReferredBy' category. |
| const [RelativeValue](../../aspose.email.personalinfo/associatedpersoncategory/relativevalue/) | The string value for the 'Relative' category. |
| const [SisterValue](../../aspose.email.personalinfo/associatedpersoncategory/sistervalue/) | The string value for the 'Sister' category. |
| const [SpouseValue](../../aspose.email.personalinfo/associatedpersoncategory/spousevalue/) | The string value for the 'Spouse' category. |

## Remarks

This class provides predefined category values for family members (Spouse, Child, Mother, Father, Parent, Brother, Sister), personal relations (Friend, Relative, Partner, DomesticPartner) and business relations (Manager, Assistant, ReferredBy), and supports custom categories through the constructor. Use the [`Category`](../associatedperson/category/) property to specify the relationship of an associated person.

The associated persons of a contact are kept in [`AssociatedPersons`](../contact/associatedpersons/), which also exposes the most common relations, such as the spouse and the manager, directly.

## Examples

[C#]

```csharp
var contact = new Contact();

// Add the spouse of the contact
contact.AssociatedPersons.Add(new AssociatedPerson
{
    Name = "Jane Doe",
    Category = AssociatedPersonCategory.Spouse
});

// Add a person whose relation none of the predefined categories covers
contact.AssociatedPersons.Add(new AssociatedPerson
{
    Name = "Richard Roe",
    Category = new AssociatedPersonCategory("Mentor")
});
```

### See Also

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


