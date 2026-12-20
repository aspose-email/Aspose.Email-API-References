---
title: "Класс VCardDeliveryAddressCollection"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.VCard.VCardDeliveryAddressCollection. Представляет коллекцию объектов VCardDeliveryAddress"
type: docs
weight: 18580
url: /ru/net/aspose.email.personalinfo.vcard/vcarddeliveryaddresscollection/
---
## VCardDeliveryAddressCollection class

Представляет коллекцию объектов [`VCardDeliveryAddress`](../vcarddeliveryaddress/).

```csharp
public sealed class VCardDeliveryAddressCollection : List<VCardDeliveryAddress>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [VCardDeliveryAddressCollection](vcarddeliveryaddresscollection/)() | Конструктор по умолчанию. |

## Замечания

Коллекция содержит адреса доставки одного [`VCardContact`](../vcardcontact/).

Он наследуется от List, поэтому доступны все операции списка, такие как `Add`, `Remove`, `Count` и индексация.

## Примеры

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");
foreach (VCardDeliveryAddress address in contact.DeliveryAddresses)
{
    Console.WriteLine(address.Street);
}
```

### См. также

* class [VCardDeliveryAddress](../vcarddeliveryaddress/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


