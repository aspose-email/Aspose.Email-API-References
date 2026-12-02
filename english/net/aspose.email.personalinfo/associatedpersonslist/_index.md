---
title: Class AssociatedPersonsList
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.AssociatedPersonsList class. A collection of AssociatedPerson objects for a contact
type: docs
weight: 18310
url: /net/aspose.email.personalinfo/associatedpersonslist/
---
## AssociatedPersonsList class

A collection of [`AssociatedPerson`](../associatedperson/) objects for a contact.

```csharp
public class AssociatedPersonsList : IList<AssociatedPerson>
```

## Constructors

| Name | Description |
| --- | --- |
| [AssociatedPersonsList](associatedpersonslist/)() | Initializes a new, empty instance of the `AssociatedPersonsList` class. |

## Properties

| Name | Description |
| --- | --- |
| [Assistant](../../aspose.email.personalinfo/associatedpersonslist/assistant/) { get; set; } | Gets or sets the name of the assistant of the contact. |
| [Brother](../../aspose.email.personalinfo/associatedpersonslist/brother/) { get; set; } | Gets or sets the name of a brother of the contact. |
| [Child](../../aspose.email.personalinfo/associatedpersonslist/child/) { get; set; } | Gets or sets the name of a child of the contact. |
| [Count](../../aspose.email.personalinfo/associatedpersonslist/count/) { get; } | Gets the number of elements contained in the ICollection. |
| [DomesticPartner](../../aspose.email.personalinfo/associatedpersonslist/domesticpartner/) { get; set; } | Gets or sets the name of the domestic partner of the contact. |
| [Father](../../aspose.email.personalinfo/associatedpersonslist/father/) { get; set; } | Gets or sets the name of the father of the contact. |
| [Friend](../../aspose.email.personalinfo/associatedpersonslist/friend/) { get; set; } | Gets or sets the name of a friend of the contact. |
| [IsReadOnly](../../aspose.email.personalinfo/associatedpersonslist/isreadonly/) { get; } | Gets a value indicating whether the list is read-only. |
| [IsSynchronized](../../aspose.email.personalinfo/associatedpersonslist/issynchronized/) { get; } | Gets a value indicating whether access to the ICollection is synchronized (thread safe). |
| [Item](../../aspose.email.personalinfo/associatedpersonslist/item/) { get; set; } | Gets or sets the element at the specified index. |
| [Manager](../../aspose.email.personalinfo/associatedpersonslist/manager/) { get; set; } | Gets or sets the name of the manager of the contact. |
| [Mother](../../aspose.email.personalinfo/associatedpersonslist/mother/) { get; set; } | Gets or sets the name of the mother of the contact. |
| [Parent](../../aspose.email.personalinfo/associatedpersonslist/parent/) { get; set; } | Gets or sets the name of a parent of the contact. |
| [Partner](../../aspose.email.personalinfo/associatedpersonslist/partner/) { get; set; } | Gets or sets the name of a business partner of the contact. |
| [ReferredBy](../../aspose.email.personalinfo/associatedpersonslist/referredby/) { get; set; } | Gets or sets the name of the person who referred the contact. |
| [Relative](../../aspose.email.personalinfo/associatedpersonslist/relative/) { get; set; } | Gets or sets the name of a relative of the contact. |
| [Sister](../../aspose.email.personalinfo/associatedpersonslist/sister/) { get; set; } | Gets or sets the name of a sister of the contact. |
| [Spouse](../../aspose.email.personalinfo/associatedpersonslist/spouse/) { get; set; } | Gets or sets the name of the spouse of the contact. |
| [SyncRoot](../../aspose.email.personalinfo/associatedpersonslist/syncroot/) { get; } | Gets an object that can be used to synchronize access to the ICollection. |

## Methods

| Name | Description |
| --- | --- |
| [Add](../../aspose.email.personalinfo/associatedpersonslist/add/)(AssociatedPerson) | Adds an associated person to the end of the list. |
| [Clear](../../aspose.email.personalinfo/associatedpersonslist/clear/)() | Removes all items from the list. |
| [Contains](../../aspose.email.personalinfo/associatedpersonslist/contains/)(AssociatedPerson) | Determines whether the list contains a specific value. |
| [CopyTo](../../aspose.email.personalinfo/associatedpersonslist/copyto/)(AssociatedPerson[], int) | Copies the elements to an array, starting at a particular array index. |
| [GetEnumerator](../../aspose.email.personalinfo/associatedpersonslist/getenumerator/)() | Returns an enumerator that iterates through a collection. |
| [IndexOf](../../aspose.email.personalinfo/associatedpersonslist/indexof/)(AssociatedPerson) | Determines the index of a specific item in the list. |
| [Insert](../../aspose.email.personalinfo/associatedpersonslist/insert/)(int, AssociatedPerson) | Inserts an item to the list at the specified index. |
| [Remove](../../aspose.email.personalinfo/associatedpersonslist/remove/)(AssociatedPerson) | Removes the first occurrence of a specific associated person from the list. |
| [RemoveAt](../../aspose.email.personalinfo/associatedpersonslist/removeat/)(int) | Removes the list item at the specified index. |

## Remarks

This class provides a strongly-typed list of the people related to a contact, with convenience properties for the common relations (spouse, children, parents, siblings, friend, relative, manager, assistant, referred by, partner and domestic partner). Each relation can have one preferred person, marked with [`Prefered`](../associatedperson/prefered/) set to `true`, which is the one the convenience properties return.

Use [`AssociatedPersons`](../contact/associatedpersons/) to access the associated persons of a contact.

## Examples

[C#]

```csharp
var contact = new Contact();

// Set the common relations through the convenience properties
contact.AssociatedPersons.Spouse = "Jane Doe";
contact.AssociatedPersons.Manager = "Richard Roe";

// Add a person whose relation none of the predefined categories covers
contact.AssociatedPersons.Add(new AssociatedPerson
{
    Name = "Mary Major",
    Category = new AssociatedPersonCategory("Mentor"),
    Prefered = true
});
```

### See Also

* class [AssociatedPerson](../associatedperson/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


