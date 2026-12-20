---
title: "Перечисление VCardValueLocation"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.PersonalInfo.VCard.VCardValueLocation. Перечисляет способы хранения значения свойства vCard в самом файле или в виде ссылки на него."
type: docs
weight: 18840
url: /ru/net/aspose.email.personalinfo.vcard/vcardvaluelocation/
---
## VCardValueLocation enumeration

Перечисляет способы хранения значения свойства vCard: в самом файле или в виде ссылки на него.

```csharp
public enum VCardValueLocation
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| INLINE | `0` | Значение хранится непосредственно в vCard, что является значением по умолчанию. |
| URL | `1` | Значение представляет собой URL, указывающий на данные. |
| CID | `2` | Значение — идентификатор содержимого, ссылающийся на MIME‑часть сообщения, в котором был vCard. |
| URI | `3` | Значение — URI, указывающий на данные; такой формат используется в vCard 4.0. |

## Замечания

Это соответствует параметру VALUE свойства vCard. Это важно для свойств, содержащих двоичные данные, таких как [`VCardPhoto`](../vcardphoto/) и [`VCardSound`](../vcardsound/), где данные могут быть встроены в файл или находиться вне него и указываться адресом.

### См. также

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


