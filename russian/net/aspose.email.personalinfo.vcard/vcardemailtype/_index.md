---
title: "Перечисление VCardEmailType"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.PersonalInfo.VCard.VCardEmailType. Перечисляет типы электронных адресов, которые может содержать vCard"
type: docs
weight: 18620
url: /ru/net/aspose.email.personalinfo.vcard/vcardemailtype/
---
## VCardEmailType enumeration

Перечисляет типы электронных адресов, которые может содержать vCard.

```csharp
[Flags]
public enum VCardEmailType
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| None | `0` | Тип не указан. |
| INTERNET | `1` | Обычный интернет-адрес электронной почты. |
| PREF | `2` | Адрес, который следует использовать перед всеми остальными. |
| AOL | `4` | Адрес America Online. |
| ATTMAIL | `8` | Адрес AT&amp;T Mail. |
| CIS | `10` | Адрес CompuServe Information Service. |
| EWORLD | `20` | Адрес eWorld. |
| IBMMAIL | `40` | Адрес IBM Mail. |
| MCIMAIL | `80` | Адрес MCI Mail. |
| POWERSHARE | `100` | Адрес PowerShare. |
| PRODIGY | `200` | Адрес Prodigy Information Service. |
| TLX | `400` | Номер телекса. |
| X400 | `800` | Адрес службы X.400. |
| IM | `1000` | Адрес мгновенных сообщений. |
| APPLELINK | `2000` | Адрес AppleLink. |

## Замечания

Это перечисление поддерживает побитовые комбинации, поэтому адрес может быть отмечен одновременно как интернет‑адрес и как предпочтительный.

Используйте его с [`EmailType`](../vcardemail/emailtype/). Он соответствует параметру TYPE свойства EMAIL vCard. Большинство значений обозначают онлайн‑сервисы 1990‑х годов и сохраняются ради старых файлов; INTERNET — тот, который используется сегодня.

## Примеры

[C#]

```csharp
// Предпочтительный интернет‑адрес
var type = VCardEmailType.INTERNET | VCardEmailType.PREF;
```

### См. также

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


