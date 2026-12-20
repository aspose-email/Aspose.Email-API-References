---
title: "Класс VCardFullName"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.PersonalInfo.VCard.VCardFullName class. Представляет свойство структурированного имени vCard N — имя контакта, разбитое на части"
type: docs
weight: 18640
url: /ru/net/aspose.email.personalinfo.vcard/vcardfullname/
---
## VCardFullName class

Представляет структурированное свойство имени vCard (N): имя контакта, разбитое на части.

```csharp
public sealed class VCardFullName : VCardHeaderInfo
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [VCardFullName](vcardfullname/)() | Инициализирует новый экземпляр класса `VCardFullName` со всеми его частями, не установленными. |

## Свойства

| Имя | Описание |
| --- | --- |
| [FamilyName](../../aspose.email.personalinfo.vcard/vcardfullname/familyname/) { get; set; } | Получает или задает фамилию контакта. |
| [GivenName](../../aspose.email.personalinfo.vcard/vcardfullname/givenname/) { get; set; } | Получает или задает имя контакта. |
| [HonorificPostfixes](../../aspose.email.personalinfo.vcard/vcardfullname/honorificpostfixes/) { get; set; } | Получает или задает почетные постфиксы контакта. |
| [HonorificPrefixes](../../aspose.email.personalinfo.vcard/vcardfullname/honorificprefixes/) { get; set; } | Получает или задает почетные префиксы контакта. |
| [MiddleName](../../aspose.email.personalinfo.vcard/vcardfullname/middlename/) { get; set; } | Получает или задает отчество контакта. |
| [Parameters](../../aspose.email.personalinfo.vcard/vcardheaderinfo/parameters/) { get; } | Получает параметры свойства. |
| [ValueLocation](../../aspose.email.personalinfo.vcard/vcardheaderinfo/valuelocation/) { get; set; } | Получает или задает, хранится ли значение свойства в vCard или ссылается на него. |

## Методы

| Имя | Описание |
| --- | --- |
| override [ToString](../../aspose.email.personalinfo.vcard/vcardfullname/tostring/)() | Возвращает строку, представляющую текущий объект. |

## Замечания

Имя контакта хранится в [`FullName`](../vcardidentificationinfo/fullname/). Для того же имени в виде одной строки, готовой к отображению пользователю, смотрите [`DisplayName`](../vcardidentificationinfo/displayname/).

Каждая часть является необязательной, поэтому vCard может содержать только фамилию.

## Примеры

[C#]

```csharp
var name = new VCardFullName();
name.HonorificPrefixes = "Dr.";
name.GivenName = "John";
name.MiddleName = "Michael";
name.FamilyName = "Doe";
name.HonorificPostfixes = "Jr.";
```

### См. также

* class [VCardHeaderInfo](../vcardheaderinfo/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


