---
title: "Класс VCardTelephoneNumberCollection"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.PersonalInfo.VCard.VCardTelephoneNumberCollection класс. Представляет коллекцию объектов VCardTelephoneNumber"
type: docs
weight: 18790
url: /ru/net/aspose.email.personalinfo.vcard/vcardtelephonenumbercollection/
---
## VCardTelephoneNumberCollection class

Представляет коллекцию объектов [`VCardTelephoneNumber`](../vcardtelephonenumber/).

```csharp
public sealed class VCardTelephoneNumberCollection : List<VCardTelephoneNumber>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [VCardTelephoneNumberCollection](vcardtelephonenumbercollection/)() | Конструктор по умолчанию. |

## Замечания

Коллекция содержит телефонные номера одного [`VCardContact`](../vcardcontact/).

Он наследуется от List, поэтому доступны все операции списка, такие как `Add`, `Remove`, `Count` и индексация.

## Примеры

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");
foreach (VCardTelephoneNumber number in contact.TelephoneNumbers)
{
    Console.WriteLine(number.TelephoneNumber);
}
```

### См. также

* class [VCardTelephoneNumber](../vcardtelephonenumber/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


