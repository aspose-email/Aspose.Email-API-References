---
title: Class PhoneNumberList
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.PhoneNumberList class. A collection of PhoneNumber objects for a contact
type: docs
weight: 18470
url: /net/aspose.email.personalinfo/phonenumberlist/
---
## PhoneNumberList class

A collection of [`PhoneNumber`](../phonenumber/) objects for a contact.

```csharp
public class PhoneNumberList : IList<PhoneNumber>
```

## Constructors

| Name | Description |
| --- | --- |
| [PhoneNumberList](phonenumberlist/)() | The default constructor. |

## Properties

| Name | Description |
| --- | --- |
| [Assistant](../../aspose.email.personalinfo/phonenumberlist/assistant/) { get; set; } | Gets or sets the phone number of the assistant of the contact. |
| [Callback](../../aspose.email.personalinfo/phonenumberlist/callback/) { get; set; } | Gets or sets the callback phone number of the contact. |
| [Car](../../aspose.email.personalinfo/phonenumberlist/car/) { get; set; } | Gets or sets the car phone number of the contact. |
| [Company](../../aspose.email.personalinfo/phonenumberlist/company/) { get; set; } | Gets or sets the main phone number of the company of the contact. |
| [Count](../../aspose.email.personalinfo/phonenumberlist/count/) { get; } | Gets the number of elements contained in the ICollection. |
| [Custom](../../aspose.email.personalinfo/phonenumberlist/custom/) { get; set; } | Gets or sets the phone number of the contact that has no predefined category. |
| [Fax](../../aspose.email.personalinfo/phonenumberlist/fax/) { get; set; } | Gets or sets the fax number of the contact. |
| [Home](../../aspose.email.personalinfo/phonenumberlist/home/) { get; set; } | Gets or sets the home phone number of the contact. |
| [HomeFax](../../aspose.email.personalinfo/phonenumberlist/homefax/) { get; set; } | Gets or sets the home fax number of the contact. |
| [Isdn](../../aspose.email.personalinfo/phonenumberlist/isdn/) { get; set; } | Gets or sets the ISDN phone number of the contact. |
| [IsReadOnly](../../aspose.email.personalinfo/phonenumberlist/isreadonly/) { get; } | Gets a value indicating whether the list is read-only. |
| [Item](../../aspose.email.personalinfo/phonenumberlist/item/) { get; set; } | Gets or sets the element at the specified index. |
| [Mobile](../../aspose.email.personalinfo/phonenumberlist/mobile/) { get; set; } | Gets or sets the mobile phone number of the contact. |
| [Pager](../../aspose.email.personalinfo/phonenumberlist/pager/) { get; set; } | Gets or sets the pager number of the contact. |
| [Prefered](../../aspose.email.personalinfo/phonenumberlist/prefered/) { get; set; } | Gets or sets the primary phone number of the contact. |
| [Radio](../../aspose.email.personalinfo/phonenumberlist/radio/) { get; set; } | Gets or sets the radio phone number of the contact. |
| [Telex](../../aspose.email.personalinfo/phonenumberlist/telex/) { get; set; } | Gets or sets the telex number of the contact. |
| [TtyTdd](../../aspose.email.personalinfo/phonenumberlist/ttytdd/) { get; set; } | Gets or sets the TTY/TDD number of the contact. |
| [Work](../../aspose.email.personalinfo/phonenumberlist/work/) { get; set; } | Gets or sets the work phone number of the contact. |
| [WorkFax](../../aspose.email.personalinfo/phonenumberlist/workfax/) { get; set; } | Gets or sets the work fax number of the contact. |

## Methods

| Name | Description |
| --- | --- |
| [Add](../../aspose.email.personalinfo/phonenumberlist/add/)(PhoneNumber) | Adds a phone number to the end of the list. |
| [Clear](../../aspose.email.personalinfo/phonenumberlist/clear/)() | Removes all items from the list. |
| [Contains](../../aspose.email.personalinfo/phonenumberlist/contains/)(PhoneNumber) | Determines whether the list contains a specific value. |
| [CopyTo](../../aspose.email.personalinfo/phonenumberlist/copyto/)(PhoneNumber[], int) | Copies the elements to an array, starting at a particular array index. |
| [GetEnumerator](../../aspose.email.personalinfo/phonenumberlist/getenumerator/)() | Returns an enumerator that iterates through a collection. |
| [IndexOf](../../aspose.email.personalinfo/phonenumberlist/indexof/)(PhoneNumber) | Determines the index of a specific item in the list. |
| [Insert](../../aspose.email.personalinfo/phonenumberlist/insert/)(int, PhoneNumber) | Inserts an item to the list at the specified index. |
| [Remove](../../aspose.email.personalinfo/phonenumberlist/remove/)(PhoneNumber) | Removes the first occurrence of a specific phone number from the list. |
| [RemoveAt](../../aspose.email.personalinfo/phonenumberlist/removeat/)(int) | Removes the list item at the specified index. |

## Remarks

This class provides a strongly-typed list of phone numbers with convenience properties for accessing common categories (Home, Work, Mobile, Fax, Pager, etc.). Each category can have one preferred phone number marked with [`Prefered`](../phonenumber/prefered/) set to `true`.

Use [`PhoneNumbers`](../contact/phonenumbers/) to access the phone numbers collection of a contact.

## Examples

[C#]

```csharp
var contact = new Contact();

// Set work phone using convenience property
contact.PhoneNumbers.Work = "+1 (555) 123-4567";

// Set mobile phone using convenience property
contact.PhoneNumbers.Mobile = "+1 (555) 987-6543";

// Access phones by category
var workPhone = contact.PhoneNumbers.Work;
var mobilePhone = contact.PhoneNumbers.Mobile;
```

### See Also

* class [PhoneNumber](../phonenumber/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


