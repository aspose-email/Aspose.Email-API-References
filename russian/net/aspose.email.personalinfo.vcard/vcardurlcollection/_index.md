---
title: "Класс VCardUrlCollection"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.PersonalInfo.VCard.VCardUrlCollection class. Представляет коллекцию объектов VCardUrl."
type: docs
weight: 18820
url: /ru/net/aspose.email.personalinfo.vcard/vcardurlcollection/
---
## VCardUrlCollection class

Представляет коллекцию объектов [`VCardUrl`](../vcardurl/).

```csharp
public sealed class VCardUrlCollection : List<VCardUrl>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [VCardUrlCollection](vcardurlcollection/)() | Конструктор по умолчанию. |

## Замечания

Коллекция содержит веб‑адреса одного [`VCardContact`](../vcardcontact/).

Он наследуется от List, поэтому доступны все операции списка, такие как `Add`, `Remove`, `Count` и индексация.

## Примеры

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");
foreach (VCardUrl url in contact.ExplanatoryInfo.Urls)
{
    Console.WriteLine(url.Url);
}
```

### См. также

* class [VCardUrl](../vcardurl/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


