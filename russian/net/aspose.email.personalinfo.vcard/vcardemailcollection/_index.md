---
title: "Класс VCardEmailCollection"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.VCard.VCardEmailCollection. Представляет коллекцию объектов VCardEmail"
type: docs
weight: 18610
url: /ru/net/aspose.email.personalinfo.vcard/vcardemailcollection/
---
## VCardEmailCollection class

Представляет коллекцию объектов [`VCardEmail`](../vcardemail/).

```csharp
public sealed class VCardEmailCollection : List<VCardEmail>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [VCardEmailCollection](vcardemailcollection/)() | Конструктор по умолчанию. |

## Замечания

Коллекция содержит электронные адреса одного [`VCardContact`](../vcardcontact/).

Он наследуется от List, поэтому доступны все операции списка, такие как `Add`, `Remove`, `Count` и индексация.

## Примеры

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");
foreach (VCardEmail email in contact.Emails)
{
    Console.WriteLine(email.EmailAddress);
}
```

### См. также

* class [VCardEmail](../vcardemail/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


