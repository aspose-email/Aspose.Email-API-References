---
title: "Класс VCardLabel"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.VCard.VCardLabel. Представляет свойство LABEL vCard — адрес доставки в виде отформатированного текста, готового к печати на почтовой этикетке."
type: docs
weight: 18680
url: /ru/net/aspose.email.personalinfo.vcard/vcardlabel/
---
## VCardLabel class

Представляет свойство метки VCard (LABEL): адрес доставки в виде отформатированного текста, готовый к печати на почтовой этикетке.

```csharp
public sealed class VCardLabel
```

## Свойства

| Имя | Описание |
| --- | --- |
| [Address](../../aspose.email.personalinfo.vcard/vcardlabel/address/) { get; set; } | Получает или задает адрес доставки в виде отформатированного текста. |
| [AddressType](../../aspose.email.personalinfo.vcard/vcardlabel/addresstype/) { get; set; } | Получает или задает тип адреса. |

## Замечания

Метки контакта хранятся в [`Labels`](../vcardcontact/labels/). Метка содержит тот же адрес, что и [`VCardDeliveryAddress`](../vcarddeliveryaddress/), но в виде одного блока текста, а не разбитого на части, поэтому разрывы строк в [`Address`](./address/) имеют значение.

Установите для метки такой же [`AddressType`](./addresstype/), как у соответствующего адреса доставки, чтобы читатель мог сопоставить их.

### См. также

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


