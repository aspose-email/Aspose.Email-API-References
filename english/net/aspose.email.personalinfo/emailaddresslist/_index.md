---
title: Class EmailAddressList
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.EmailAddressList class. A collection of EmailAddress objects for a contact
type: docs
weight: 18370
url: /net/aspose.email.personalinfo/emailaddresslist/
---
## EmailAddressList class

A collection of [`EmailAddress`](../emailaddress/) objects for a contact.

```csharp
public class EmailAddressList : IList<EmailAddress>
```

## Constructors

| Name | Description |
| --- | --- |
| [EmailAddressList](emailaddresslist/)() | Initializes a new, empty instance of the `EmailAddressList` class. |

## Properties

| Name | Description |
| --- | --- |
| [Count](../../aspose.email.personalinfo/emailaddresslist/count/) { get; } | Gets the number of elements contained in the ICollection. |
| [Email](../../aspose.email.personalinfo/emailaddresslist/email/) { get; set; } | Default email3 address. |
| [Email1](../../aspose.email.personalinfo/emailaddresslist/email1/) { get; set; } | Default email1 address. |
| [Email2](../../aspose.email.personalinfo/emailaddresslist/email2/) { get; set; } | Default email2 address. |
| [Email3](../../aspose.email.personalinfo/emailaddresslist/email3/) { get; set; } | Default email3 address. |
| [Home](../../aspose.email.personalinfo/emailaddresslist/home/) { get; set; } | Default home email address. |
| [IsReadOnly](../../aspose.email.personalinfo/emailaddresslist/isreadonly/) { get; } | Gets a value indicating whether the list is read-only. |
| [Item](../../aspose.email.personalinfo/emailaddresslist/item/) { get; set; } | Default email address for specified category. (2 indexers) |
| [SyncRoot](../../aspose.email.personalinfo/emailaddresslist/syncroot/) { get; } | Gets an object that can be used to synchronize access to the ICollection. |
| [Work](../../aspose.email.personalinfo/emailaddresslist/work/) { get; set; } | Default work email address. |

## Methods

| Name | Description |
| --- | --- |
| [Add](../../aspose.email.personalinfo/emailaddresslist/add/)(EmailAddress) | Adds an email address to the end of the list. |
| [Clear](../../aspose.email.personalinfo/emailaddresslist/clear/)() | Removes all items from the list. |
| [Contains](../../aspose.email.personalinfo/emailaddresslist/contains/)(EmailAddress) | Determines whether the list contains a specific value. |
| [CopyTo](../../aspose.email.personalinfo/emailaddresslist/copyto/)(EmailAddress[], int) | Copies the elements to an array, starting at a particular array index. |
| [GetEnumerator](../../aspose.email.personalinfo/emailaddresslist/getenumerator/)() | Returns an enumerator that iterates through a collection. |
| [IndexOf](../../aspose.email.personalinfo/emailaddresslist/indexof/)(EmailAddress) | Determines the index of a specific item in the list. |
| [Insert](../../aspose.email.personalinfo/emailaddresslist/insert/)(int, EmailAddress) | Inserts an item to the list at the specified index. |
| [Remove](../../aspose.email.personalinfo/emailaddresslist/remove/)(EmailAddress) | Removes the first occurrence of a specific email address from the list. |
| [RemoveAt](../../aspose.email.personalinfo/emailaddresslist/removeat/)(int) | Removes the list item at the specified index. |

## Remarks

This class provides a strongly-typed list of email addresses with convenience properties for accessing common categories (Work, Home, Email1-3). Each category can have one preferred email address marked with [`Prefered`](../emailaddress/prefered/) set to `true`.

Use [`EmailAddresses`](../contact/emailaddresses/) to access the email addresses collection of a contact.

## Examples

[C#]

```csharp
var contact = new Contact();

// Set work email using convenience property
contact.EmailAddresses.Work = new EmailAddress("john.doe@company.com");

// Set home email using convenience property
contact.EmailAddresses.Home = new EmailAddress("john.doe@gmail.com");

// Add custom category email
var customEmail = new EmailAddress("client@company.com");
customEmail.Category = new EmailAddressCategory("Client");
contact.EmailAddresses.Add(customEmail);

// Access emails by category
var workEmail = contact.EmailAddresses.Work;
var homeEmail = contact.EmailAddresses.Home;
```

### See Also

* class [EmailAddress](../emailaddress/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


