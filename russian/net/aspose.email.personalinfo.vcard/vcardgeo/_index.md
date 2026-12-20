---
title: "Класс VCardGeo"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.PersonalInfo.VCard.VCardGeo класс. Представляет свойство географического положения vCard GEO — координаты контакта."
type: docs
weight: 18650
url: /ru/net/aspose.email.personalinfo.vcard/vcardgeo/
---
## VCardGeo class

Представляет свойство географического положения vCard (GEO): координаты контакта.

```csharp
public sealed class VCardGeo
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [VCardGeo](vcardgeo/)() | Инициализирует новый экземпляр класса `VCardGeo` с обеими координатами, установленными в ноль. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Latitude](../../aspose.email.personalinfo.vcard/vcardgeo/latitude/) { get; set; } | Получает или задает широту позиции. |
| [Longitude](../../aspose.email.personalinfo.vcard/vcardgeo/longitude/) { get; set; } | Получает или задает долготу позиции. |

## Замечания

Позиция контакта хранится в [`Geo`](../vcardcontact/geo/). Обычно она указывает на место, описываемое адресом контакта.

## Примеры

[C#]

```csharp
var geo = new VCardGeo();
geo.Latitude = 40.7128f;
geo.Longitude = -74.0060f;
```

### См. также

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


