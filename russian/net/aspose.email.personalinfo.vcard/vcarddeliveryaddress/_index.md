---
title: "Класс VCardDeliveryAddress"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.VCard.VCardDeliveryAddress. Представляет свойство адреса доставки vCard ADR, разбитое на части"
type: docs
weight: 18570
url: /ru/net/aspose.email.personalinfo.vcard/vcarddeliveryaddress/
---
## VCardDeliveryAddress class

Представляет свойство адреса доставки vCard (ADR), разбитое на части.

```csharp
public sealed class VCardDeliveryAddress
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [VCardDeliveryAddress](vcarddeliveryaddress/)() | Инициализирует новый экземпляр класса `VCardDeliveryAddress` без установки каких-либо частей. |

## Свойства

| Имя | Описание |
| --- | --- |
| [AddressType](../../aspose.email.personalinfo.vcard/vcarddeliveryaddress/addresstype/) { get; set; } | Получает или задает тип адреса. |
| [CountryName](../../aspose.email.personalinfo.vcard/vcarddeliveryaddress/countryname/) { get; set; } | Получает или задает страну адреса. |
| [ExtendedAddress](../../aspose.email.personalinfo.vcard/vcarddeliveryaddress/extendedaddress/) { get; set; } | Получает или задает расширенную часть адреса. |
| [Locality](../../aspose.email.personalinfo.vcard/vcarddeliveryaddress/locality/) { get; set; } | Получает или задает город или поселок в адресе. |
| [PoBox](../../aspose.email.personalinfo.vcard/vcarddeliveryaddress/pobox/) { get; set; } | Получает или задает абонентский ящик адреса. |
| [PostalCode](../../aspose.email.personalinfo.vcard/vcarddeliveryaddress/postalcode/) { get; set; } | Получает или задает почтовый индекс адреса. |
| [Region](../../aspose.email.personalinfo.vcard/vcarddeliveryaddress/region/) { get; set; } | Получает или задает штат, провинцию или регион адреса. |
| [Street](../../aspose.email.personalinfo.vcard/vcarddeliveryaddress/street/) { get; set; } | Получает или задает улицу адреса. |

## Замечания

Адреса контакта хранятся в [`DeliveryAddresses`](../vcardcontact/deliveryaddresses/). Установите [`AddressType`](./addresstype/), чтобы указать тип адреса; значение может комбинировать несколько типов.

Для того же адреса в виде единого блока текста, готового к печати на этикетке, см. [`VCardLabel`](../vcardlabel/).

## Примеры

[C#]

```csharp
var address = new VCardDeliveryAddress();
address.Street = "123 Main Street";
address.Locality = "New York";
address.Region = "NY";
address.PostalCode = "10001";
address.CountryName = "United States of America";
address.AddressType = VCardDeliveryAddressType.WORK | VCardDeliveryAddressType.POSTAL;
```

### См. также

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


