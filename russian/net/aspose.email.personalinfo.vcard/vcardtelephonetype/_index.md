---
title: "Перечисление VCardTelephoneType"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.PersonalInfo.VCard.VCardTelephoneType. Перечисляет типы телефонных номеров, которые может содержать vCard."
type: docs
weight: 18800
url: /ru/net/aspose.email.personalinfo.vcard/vcardtelephonetype/
---
## VCardTelephoneType enumeration

Перечисляет типы телефонных номеров, которые может содержать vCard.

```csharp
[Flags]
public enum VCardTelephoneType
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| None | `0` | Тип не указан. |
| VOICE | `1` | Номер, принимающий голосовые вызовы. |
| PREF | `2` | Номер, используемый перед всеми остальными. |
| WORK | `4` | Номер в месте работы контакта. |
| HOME | `8` | Номер дома контакта. |
| FAX | `10` | Факсимильный (факс) номер. |
| CELL | `20` | Мобильный (сотовый) номер. |
| PAGER | `40` | Номер пейджера. |
| BBS | `80` | Номер службы доски объявлений. |
| MODEM | `100` | Номер, отвечаемый модемом. |
| CAR | `200` | Номер телефона в автомобиле. |
| ISDN | `400` | ISDN‑номер. |
| VIDEO | `800` | Номер, принимающий видеовызовы. |
| PCS | `1000` | Номер персональных коммуникационных сервисов (PCS). |
| MSG | `2000` | Номер с сервисом обмена сообщениями. |
| RADIO | `4000` | Радиотелефонный номер. |
| MAIN | `8000` | Основной номер организации контакта. |
| ASSISTANT | `10000` | Номер помощника контакта. |
| OTHER | `20000` | Номер, который не описывается ни одним из остальных типов. |

## Замечания

Это перечисление поддерживает побитовые комбинации, потому что один номер часто относится к нескольким типам одновременно: например, мобильный номер, который также является предпочтительным.

Используйте его с [`TelephoneType`](../vcardtelephonenumber/telephonetype/). Он соответствует параметру TYPE свойства vCard TEL.

## Примеры

[C#]

```csharp
// Рабочий мобильный номер, который является предпочтительным
var type = VCardTelephoneType.CELL | VCardTelephoneType.WORK | VCardTelephoneType.PREF;
```

### См. также

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


