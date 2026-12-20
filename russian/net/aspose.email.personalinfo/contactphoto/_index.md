---
title: "Класс ContactPhoto"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.ContactPhoto. Представляет изображение фотографии, связанное с контактом"
type: docs
weight: 18330
url: /ru/net/aspose.email.personalinfo/contactphoto/
---
## ContactPhoto class

Представляет фотографию, связанную с контактом.

```csharp
public class ContactPhoto
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ContactPhoto](contactphoto/)(byte[], MapiContactPhotoImageFormat) | Инициализирует новый экземпляр класса `ContactPhoto` с указанными данными изображения и форматом. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Data](../../aspose.email.personalinfo/contactphoto/data/) { get; } | Получает данные изображения. |
| [Id](../../aspose.email.personalinfo/contactphoto/id/) { get; } | Получает идентификационную информацию объекта. |
| [PhotoImageFormat](../../aspose.email.personalinfo/contactphoto/photoimageformat/) { get; } | Получает тип фотографии. |

## Замечания

Этот класс хранит данные фотографии контакта в виде массива байтов вместе с информацией о формате изображения. Используйте [`Photo`](../contact/photo/) для назначения фотографии контакту.

Поддерживаемые форматы изображений определяются [`MapiContactPhotoImageFormat`](../../aspose.email.mapi/mapicontactphotoimageformat/), включая JPEG, PNG и другие распространённые форматы изображений.

## Примеры

[C#]

```csharp
var contact = new Contact();
contact.GivenName = "John";
contact.Surname = "Doe";

// Загрузить фотографию из файла
byte[] photoData = File.ReadAllBytes("photo.jpg");
var photo = new ContactPhoto(photoData, MapiContactPhotoImageFormat.Jpeg);

// Назначить фотографию контакту
contact.Photo = photo;
```

### См. также

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


