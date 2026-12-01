---
title: Class InstantMessengerCategory
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.InstantMessengerCategory class. Represents the service of an instant messenger address such as Skype Jabber or Custom
type: docs
weight: 18430
url: /net/aspose.email.personalinfo/instantmessengercategory/
---
## InstantMessengerCategory class

Represents the service of an instant messenger address, such as Skype, Jabber, or Custom.

```csharp
public class InstantMessengerCategory : IEquatable<InstantMessengerCategory>
```

## Constructors

| Name | Description |
| --- | --- |
| [InstantMessengerCategory](instantmessengercategory/)(string) | Initializes a new instance of the `InstantMessengerCategory` class with the 'Custom' category and the specified description. |

## Properties

| Name | Description |
| --- | --- |
| static [AIM](../../aspose.email.personalinfo/instantmessengercategory/aim/) { get; } | Gets the category of an AOL Instant Messenger (AIM) account. |
| static [Custom](../../aspose.email.personalinfo/instantmessengercategory/custom/) { get; } | Gets the 'Custom' category with an empty description. |
| static [GoogleTalk](../../aspose.email.personalinfo/instantmessengercategory/googletalk/) { get; } | Gets the category of a Google Talk account. |
| static [ICQ](../../aspose.email.personalinfo/instantmessengercategory/icq/) { get; } | Gets the category of an ICQ account. |
| static [ImAddress1](../../aspose.email.personalinfo/instantmessengercategory/imaddress1/) { get; } | Gets the category of the first generic instant messenger address of a contact. |
| static [ImAddress2](../../aspose.email.personalinfo/instantmessengercategory/imaddress2/) { get; } | Gets the category of the second generic instant messenger address of a contact. |
| static [ImAddress3](../../aspose.email.personalinfo/instantmessengercategory/imaddress3/) { get; } | Gets the category of the third generic instant messenger address of a contact. |
| static [Jabber](../../aspose.email.personalinfo/instantmessengercategory/jabber/) { get; } | Gets the category of a Jabber (XMPP) account. |
| static [MSN](../../aspose.email.personalinfo/instantmessengercategory/msn/) { get; } | Gets the category of an MSN Messenger account. |
| static [QQ](../../aspose.email.personalinfo/instantmessengercategory/qq/) { get; } | Gets the category of a Tencent QQ account. |
| static [Skype](../../aspose.email.personalinfo/instantmessengercategory/skype/) { get; } | Gets the category of a Skype account. |
| static [Yahoo](../../aspose.email.personalinfo/instantmessengercategory/yahoo/) { get; } | Gets the category of a Yahoo! Messenger account. |
| [Description](../../aspose.email.personalinfo/instantmessengercategory/description/) { get; } | Gets the description for the 'Custom' category of an instant messenger address. |
| [Value](../../aspose.email.personalinfo/instantmessengercategory/value/) { get; } | Gets the category of an instant messenger address. |

## Methods

| Name | Description |
| --- | --- |
| virtual [Equals](../../aspose.email.personalinfo/instantmessengercategory/equals/#equals)(InstantMessengerCategory) | Determines whether the specified category is equal to the current one. |
| override [Equals](../../aspose.email.personalinfo/instantmessengercategory/equals/#equals_1)(object) | Determines whether the specified object is equal to the current object. |
| override [GetHashCode](../../aspose.email.personalinfo/instantmessengercategory/gethashcode/)() | Returns a hash code for this object. |
| override [ToString](../../aspose.email.personalinfo/instantmessengercategory/tostring/)() | Returns a string that represents the current object. |
| [operator ==](../../aspose.email.personalinfo/instantmessengercategory/op_equality/) | Determines whether the specified categories are equal. |
| [operator !=](../../aspose.email.personalinfo/instantmessengercategory/op_inequality/) | Determines whether the specified categories are not equal. |

## Fields

| Name | Description |
| --- | --- |
| const [AIMValue](../../aspose.email.personalinfo/instantmessengercategory/aimvalue/) | The string value for the 'AIM' category. |
| const [CustomValue](../../aspose.email.personalinfo/instantmessengercategory/customvalue/) | The string value for the 'Custom' category. |
| const [GoogleTalkValue](../../aspose.email.personalinfo/instantmessengercategory/googletalkvalue/) | The string value for the 'GoogleTalk' category. |
| const [ICQValue](../../aspose.email.personalinfo/instantmessengercategory/icqvalue/) | The string value for the 'ICQ' category. |
| const [ImAddress1Value](../../aspose.email.personalinfo/instantmessengercategory/imaddress1value/) | The string value for the 'ImAddress1' category. |
| const [ImAddress2Value](../../aspose.email.personalinfo/instantmessengercategory/imaddress2value/) | The string value for the 'ImAddress2' category. |
| const [ImAddress3Value](../../aspose.email.personalinfo/instantmessengercategory/imaddress3value/) | The string value for the 'ImAddress3' category. |
| const [JabberValue](../../aspose.email.personalinfo/instantmessengercategory/jabbervalue/) | The string value for the 'Jabber' category. |
| const [MSNValue](../../aspose.email.personalinfo/instantmessengercategory/msnvalue/) | The string value for the 'MSN' category. |
| const [QQValue](../../aspose.email.personalinfo/instantmessengercategory/qqvalue/) | The string value for the 'QQ' category. |
| const [SkypeValue](../../aspose.email.personalinfo/instantmessengercategory/skypevalue/) | The string value for the 'Skype' category. |
| const [YahooValue](../../aspose.email.personalinfo/instantmessengercategory/yahoovalue/) | The string value for the 'Yahoo' category. |

## Remarks

This class provides predefined category values for the common messaging services (GoogleTalk, AIM, Yahoo, Skype, QQ, MSN, ICQ, Jabber), for the three generic slots Microsoft Outlook stores (ImAddress1 to ImAddress3), and supports custom categories through the constructor. Use the [`Category`](../instantmessengeraddress/category/) property to specify the service of an address.

The instant messenger addresses of a contact are kept in [`InstantMessengers`](../contact/instantmessengers/), which also exposes the common services directly.

## Examples

[C#]

```csharp
var contact = new Contact();

// Add a Skype address
contact.InstantMessengers.Add(new InstantMessengerAddress
{
    Address = "john.doe.skype",
    Category = InstantMessengerCategory.Skype
});

// Add an address of a service none of the predefined categories covers
contact.InstantMessengers.Add(new InstantMessengerAddress
{
    Address = "@john_doe:matrix.org",
    Category = new InstantMessengerCategory("Matrix")
});
```

### See Also

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


