---
title: Class InstantMessengerList
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.InstantMessengerList class. A collection of InstantMessengerAddress objects for a contact
type: docs
weight: 18440
url: /net/aspose.email.personalinfo/instantmessengerlist/
---
## InstantMessengerList class

A collection of [`InstantMessengerAddress`](../instantmessengeraddress/) objects for a contact.

```csharp
public class InstantMessengerList : IList<InstantMessengerAddress>
```

## Constructors

| Name | Description |
| --- | --- |
| [InstantMessengerList](instantmessengerlist/)() | The default constructor. |

## Properties

| Name | Description |
| --- | --- |
| [AIM](../../aspose.email.personalinfo/instantmessengerlist/aim/) { get; set; } | Gets or sets the AOL Instant Messenger (AIM) address of the contact. |
| [Count](../../aspose.email.personalinfo/instantmessengerlist/count/) { get; } | Gets the number of elements contained in the ICollection. |
| [GoogleTalk](../../aspose.email.personalinfo/instantmessengerlist/googletalk/) { get; set; } | Gets or sets the Google Talk address of the contact. |
| [ICQ](../../aspose.email.personalinfo/instantmessengerlist/icq/) { get; set; } | Gets or sets the ICQ address of the contact. |
| [IsReadOnly](../../aspose.email.personalinfo/instantmessengerlist/isreadonly/) { get; } | Gets a value indicating whether the list is read-only. |
| [Item](../../aspose.email.personalinfo/instantmessengerlist/item/) { get; set; } | Gets or sets the instant messenger address of the contact for the specified category. (2 indexers) |
| [Jabber](../../aspose.email.personalinfo/instantmessengerlist/jabber/) { get; set; } | Gets or sets the Jabber (XMPP) address of the contact. |
| [MSN](../../aspose.email.personalinfo/instantmessengerlist/msn/) { get; set; } | Gets or sets the MSN Messenger address of the contact. |
| [QQ](../../aspose.email.personalinfo/instantmessengerlist/qq/) { get; set; } | Gets or sets the Tencent QQ address of the contact. |
| [Skype](../../aspose.email.personalinfo/instantmessengerlist/skype/) { get; set; } | Gets or sets the Skype name of the contact. |
| [Yahoo](../../aspose.email.personalinfo/instantmessengerlist/yahoo/) { get; set; } | Gets or sets the Yahoo! Messenger address of the contact. |

## Methods

| Name | Description |
| --- | --- |
| [Add](../../aspose.email.personalinfo/instantmessengerlist/add/)(InstantMessengerAddress) | Adds an instant messenger address to the end of the list. |
| [Clear](../../aspose.email.personalinfo/instantmessengerlist/clear/)() | Removes all items from the list. |
| [Contains](../../aspose.email.personalinfo/instantmessengerlist/contains/)(InstantMessengerAddress) | Determines whether the list contains a specific value. |
| [CopyTo](../../aspose.email.personalinfo/instantmessengerlist/copyto/)(InstantMessengerAddress[], int) | Copies the elements to an array, starting at a particular array index. |
| [GetEnumerator](../../aspose.email.personalinfo/instantmessengerlist/getenumerator/)() | Returns an enumerator that iterates through a collection. |
| [IndexOf](../../aspose.email.personalinfo/instantmessengerlist/indexof/)(InstantMessengerAddress) | Determines the index of a specific item in the list. |
| [Insert](../../aspose.email.personalinfo/instantmessengerlist/insert/)(int, InstantMessengerAddress) | Inserts an item to the list at the specified index. |
| [Remove](../../aspose.email.personalinfo/instantmessengerlist/remove/)(InstantMessengerAddress) | Removes the first occurrence of a specific instant messenger address from the list. |
| [RemoveAt](../../aspose.email.personalinfo/instantmessengerlist/removeat/)(int) | Removes the list item at the specified index. |

## Remarks

This class provides a strongly-typed list of instant messenger addresses with convenience properties for accessing common IM services (Skype, MSN, Yahoo, QQ, ICQ, Google Talk, Jabber, AIM). Each service can have one preferred address marked with [`Prefered`](../instantmessengeraddress/prefered/) set to `true`.

Use [`InstantMessengers`](../contact/instantmessengers/) to access the instant messenger addresses collection of a contact.

## Examples

[C#]

```csharp
var contact = new Contact();

// Set Skype using convenience property
contact.InstantMessengers.Skype = "john.doe.skype";

// Set MSN using convenience property
contact.InstantMessengers.MSN = "john.doe@hotmail.com";

// Access IMs by category
var skype = contact.InstantMessengers.Skype;
var msn = contact.InstantMessengers.MSN;
```

### See Also

* class [InstantMessengerAddress](../instantmessengeraddress/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


