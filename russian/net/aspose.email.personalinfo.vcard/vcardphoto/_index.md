---
title: "Класс VCardPhoto"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.VCard.VCardPhoto. Представляет свойство фотографии vCard — фотографию контакта или логотип их организации."
type: docs
weight: 18720
url: /ru/net/aspose.email.personalinfo.vcard/vcardphoto/
---
## VCardPhoto class

Представляет свойство фото VCard: фотографию контакта или логотип их организации.

```csharp
public sealed class VCardPhoto
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [VCardPhoto](vcardphoto/)() | Инициализирует новый экземпляр класса `VCardPhoto` без изображения. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Data](../../aspose.email.personalinfo.vcard/vcardphoto/data/) { get; set; } | Получает или задает данные изображения, встроенные в vCard. |
| [PhotoType](../../aspose.email.personalinfo.vcard/vcardphoto/phototype/) { get; set; } | Получает или задает формат изображения фотографии. |
| [Uri](../../aspose.email.personalinfo.vcard/vcardphoto/uri/) { get; set; } | Получает или задает адрес, по которому хранится изображение. |
| [ValueLocation](../../aspose.email.personalinfo.vcard/vcardphoto/valuelocation/) { get; set; } | Получает или задает, хранится ли изображение в vCard или ссылается на него. |

## Замечания

Фотография контакта хранится в [`Photo`](../vcardidentificationinfo/photo/), а логотип его организации — в [`Logo`](../vcardorganization/logo/).

Изображение либо встроено в vCard (в этом случае оно находится в [`Data`](./data/)), либо находится вне его и указывается через [`Uri`](./uri/). [`ValueLocation`](./valuelocation/) указывает, какой из вариантов применяется.

## Примеры

[C#]

```csharp
var photo = new VCardPhoto();
photo.PhotoType = VCardPhotoType.JPEG;
photo.ValueLocation = VCardValueLocation.INLINE;
photo.Data = File.ReadAllBytes("john-doe.jpg");
```

### См. также

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


