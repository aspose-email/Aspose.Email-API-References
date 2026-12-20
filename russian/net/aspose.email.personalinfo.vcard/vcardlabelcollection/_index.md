---
title: "Класс VCardLabelCollection"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.VCard.VCardLabelCollection. Представляет коллекцию объектов VCardLabel"
type: docs
weight: 18690
url: /ru/net/aspose.email.personalinfo.vcard/vcardlabelcollection/
---
## VCardLabelCollection class

Представляет коллекцию объектов [`VCardLabel`](../vcardlabel/).

```csharp
public sealed class VCardLabelCollection : List<VCardLabel>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [VCardLabelCollection](vcardlabelcollection/)() | Конструктор по умолчанию. |

## Замечания

Коллекция содержит отформатированные адреса доставки одного [`VCardContact`](../vcardcontact/).

Он наследуется от List, поэтому доступны все операции списка, такие как `Add`, `Remove`, `Count` и индексация.

## Примеры

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");
foreach (VCardLabel label in contact.Labels)
{
    Console.WriteLine(label.Address);
}
```

### См. также

* class [VCardLabel](../vcardlabel/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


