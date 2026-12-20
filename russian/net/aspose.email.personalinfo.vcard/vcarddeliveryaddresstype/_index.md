---
title: "Перечисление VCardDeliveryAddressType"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.PersonalInfo.VCard.VCardDeliveryAddressType. Перечисляет типы почтовых адресов, которые может содержать vCard."
type: docs
weight: 18590
url: /ru/net/aspose.email.personalinfo.vcard/vcarddeliveryaddresstype/
---
## VCardDeliveryAddressType enumeration

Перечисляет типы почтовых адресов, которые может содержать vCard.

```csharp
[Flags]
public enum VCardDeliveryAddressType
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| None | `0` | Тип не указан. |
| POSTAL | `1` | Адрес, на который можно отправлять почту. |
| PREF | `2` | Адрес, который следует использовать перед всеми остальными. |
| DOM | `4` | Адрес внутри страны контакта. |
| PARCEL | `8` | Адрес, по которому могут быть доставлены посылки. |
| HOME | `10` | Адрес в доме контакта. |
| WORK | `20` | Адрес на рабочем месте контакта. |
| INTL | `40` | Адрес за пределами страны контакта. |

## Замечания

Это перечисление поддерживает побитовые комбинации, поскольку один адрес часто одновременно относится к нескольким типам: например, домашний адрес, который также является предпочтительным почтовым.

Используйте его с [`AddressType`](../vcarddeliveryaddress/addresstype/). Он соответствует параметру TYPE свойства ADR vCard.

## Примеры

[C#]

```csharp
// Предпочтительный домашний почтовый адрес
var type = VCardDeliveryAddressType.HOME
    | VCardDeliveryAddressType.POSTAL
    | VCardDeliveryAddressType.PREF;
```

### См. также

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


