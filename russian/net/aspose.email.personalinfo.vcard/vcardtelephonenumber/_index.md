---
title: "Класс VCardTelephoneNumber"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.VCard.VCardTelephoneNumber. Представляет свойство телефонного номера vCard TEL"
type: docs
weight: 18780
url: /ru/net/aspose.email.personalinfo.vcard/vcardtelephonenumber/
---
## VCardTelephoneNumber class

Представляет свойство телефонного номера VCard (TEL).

```csharp
public sealed class VCardTelephoneNumber : VCardHeaderInfo
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [VCardTelephoneNumber](vcardtelephonenumber/)() | Инициализирует новый экземпляр класса `VCardTelephoneNumber` без номера и без типа. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Parameters](../../aspose.email.personalinfo.vcard/vcardheaderinfo/parameters/) { get; } | Получает параметры свойства. |
| [TelephoneNumber](../../aspose.email.personalinfo.vcard/vcardtelephonenumber/telephonenumber/) { get; set; } | Получает или задает телефонный номер. |
| [TelephoneType](../../aspose.email.personalinfo.vcard/vcardtelephonenumber/telephonetype/) { get; set; } | Получает или задает тип телефонного номера. |
| [ValueLocation](../../aspose.email.personalinfo.vcard/vcardheaderinfo/valuelocation/) { get; set; } | Получает или задает, хранится ли значение свойства в vCard или ссылается на него. |

## Замечания

Телефонные номера контакта хранятся в [`TelephoneNumbers`](../vcardcontact/telephonenumbers/). Установите [`TelephoneType`](./telephonetype/), чтобы указать тип номера; значение может комбинировать несколько типов.

## Примеры

[C#]

```csharp
var number = new VCardTelephoneNumber();
number.TelephoneNumber = "+1 555 0100";
number.TelephoneType = VCardTelephoneType.CELL | VCardTelephoneType.WORK;
```

### См. также

* class [VCardHeaderInfo](../vcardheaderinfo/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


