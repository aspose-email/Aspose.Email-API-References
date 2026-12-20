---
title: "Класс VCardUrl"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.VCard.VCardUrl. Представляет свойство URL vCard — адрес веб‑сайта, принадлежащего контакту."
type: docs
weight: 18810
url: /ru/net/aspose.email.personalinfo.vcard/vcardurl/
---
## VCardUrl class

Представляет свойство URL vCard: адрес веб‑сайта, принадлежащего контакту.

```csharp
public sealed class VCardUrl
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [VCardUrl](vcardurl/)() | Инициализирует новый экземпляр класса `VCardUrl` без типа и без адреса. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Url](../../aspose.email.personalinfo.vcard/vcardurl/url/) { get; set; } | Получает или задает адрес веб‑сайта. |
| [UrlType](../../aspose.email.personalinfo.vcard/vcardurl/urltype/) { get; set; } | Получает или задает тип веб‑сайта, на который указывает адрес. |

## Замечания

URL‑адреса контакта хранятся в [`Urls`](../vcardexplanatoryinfo/urls/). Установите [`UrlType`](./urltype/), чтобы указать тип сайта, на который указывает адрес.

## Примеры

[C#]

```csharp
var url = new VCardUrl();
url.Url = "https://www.company.com";
url.UrlType = VCardUrlType.WORK;
```

### См. также

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


