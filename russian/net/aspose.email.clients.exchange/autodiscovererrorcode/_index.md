---
title: "Перечисление AutodiscoverErrorCode"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.Clients.Exchange.AutodiscoverErrorCode. Определяет коды ошибок, которые может вернуть служба Autodiscover"
type: docs
weight: 1650
url: /ru/net/aspose.email.clients.exchange/autodiscovererrorcode/
---
## AutodiscoverErrorCode enumeration

Определяет коды ошибок, которые может вернуть сервис Autodiscover.

```csharp
public enum AutodiscoverErrorCode
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| NoError | `0` | Ошибка не произошла. |
| RedirectAddress | `1` | Вызывающая сторона должна следовать перенаправлению адреса электронной почты, которое было возвращено Autodiscover. |
| RedirectUrl | `2` | Вызывающая сторона должна следовать перенаправлению URL, которое было возвращено Autodiscover. |
| InvalidUser | `3` | Пользователь, переданный в запросе, недействителен. |
| InvalidRequest | `4` | Запрос недействителен. |
| InvalidSetting | `5` | Указанная настройка недействительна. |
| SettingIsNotAvailable | `6` | Указанная настройка недоступна. |
| ServerBusy | `7` | Сервер слишком занят, чтобы обработать запрос. |
| InvalidDomain | `8` | Запрошенный домен недействителен. |
| NotFederated | `9` | Организация не федеративна. |
| InternalServerError | `10` | Внутренняя ошибка сервера. |

### См. также

* namespace [Aspose.Email.Clients.Exchange](../../aspose.email.clients.exchange/)
* assembly [Aspose.Email](../../)


