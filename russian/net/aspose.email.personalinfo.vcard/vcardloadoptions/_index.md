---
title: "Класс VCardLoadOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.VCard.VCardLoadOptions. Представляет дополнительные параметры для загрузки VCardContact."
type: docs
weight: 18700
url: /ru/net/aspose.email.personalinfo.vcard/vcardloadoptions/
---
## VCardLoadOptions class

Представляет дополнительные параметры для загрузки [`VCardContact`](../vcardcontact/).

```csharp
public class VCardLoadOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [VCardLoadOptions](vcardloadoptions/)() | Конструктор по умолчанию. |

## Замечания

Передайте экземпляр этого класса в один из методов `Load` класса [`VCardContact`](../vcardcontact/). В настоящее время единственная настройка — PreferredEncoding, которая необходима для файлов, содержащих не‑ASCII текст без указания используемой кодировки.

## Примеры

[C#]

```csharp
var loadOptions = new VCardLoadOptions();
loadOptions.PreferredEncoding = Encoding.UTF8;

var contact = VCardContact.Load("john-doe.vcf", loadOptions);
```

### См. также

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


