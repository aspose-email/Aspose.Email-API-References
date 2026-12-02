---
title: Enum Gender
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.Gender enum. Specifies the gender of a person
type: docs
weight: 18410
url: /net/aspose.email.personalinfo/gender/
---
## Gender enumeration

Specifies the gender of a person.

```csharp
public enum Gender
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| Unspecified | `0` | Gender is not defined. The contact's gender is unspecified or unknown. |
| Female | `1` | Female gender. Used to indicate the contact identifies as female. |
| Male | `2` | Male gender. Used to indicate the contact identifies as male. |

## Remarks

Use the [`Gender`](../contact/gender/) property to specify or retrieve the gender information for a contact. This property is primarily used for contact personalization and indexing.

## Examples

[C#]

```csharp
var contact = new Contact();
contact.GivenName = "John";
contact.Surname = "Doe";
contact.Gender = Gender.Male;
```

### See Also

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


