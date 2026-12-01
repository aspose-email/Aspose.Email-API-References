---
title: Class VCardTelephoneNumber
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardTelephoneNumber class. Represents the telephone number property of a vCard TEL
type: docs
weight: 18780
url: /net/aspose.email.personalinfo.vcard/vcardtelephonenumber/
---
## VCardTelephoneNumber class

Represents the telephone number property of a vCard (TEL).

```csharp
public sealed class VCardTelephoneNumber : VCardHeaderInfo
```

## Constructors

| Name | Description |
| --- | --- |
| [VCardTelephoneNumber](vcardtelephonenumber/)() | Initializes a new instance of the `VCardTelephoneNumber` class with no number and no type. |

## Properties

| Name | Description |
| --- | --- |
| [Parameters](../../aspose.email.personalinfo.vcard/vcardheaderinfo/parameters/) { get; } | Gets the parameters of the property. |
| [TelephoneNumber](../../aspose.email.personalinfo.vcard/vcardtelephonenumber/telephonenumber/) { get; set; } | Gets or sets the telephone number. |
| [TelephoneType](../../aspose.email.personalinfo.vcard/vcardtelephonenumber/telephonetype/) { get; set; } | Gets or sets the kind of the telephone number. |
| [ValueLocation](../../aspose.email.personalinfo.vcard/vcardheaderinfo/valuelocation/) { get; set; } | Gets or sets whether the value of the property is stored in the vCard or referenced from it. |

## Remarks

The telephone numbers of a contact are held in [`TelephoneNumbers`](../vcardcontact/telephonenumbers/). Set [`TelephoneType`](./telephonetype/) to say what kind of number it is; the value may combine several kinds.

## Examples

[C#]

```csharp
var number = new VCardTelephoneNumber();
number.TelephoneNumber = "+1 555 0100";
number.TelephoneType = VCardTelephoneType.CELL | VCardTelephoneType.WORK;
```

### See Also

* class [VCardHeaderInfo](../vcardheaderinfo/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


