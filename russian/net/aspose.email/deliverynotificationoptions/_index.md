---
title: "Перечисление DeliveryNotificationOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.DeliveryNotificationOptions. Определяет, когда SMTP‑сервер отправляет уведомление о статусе доставки отправителю. Значения могут быть объединены"
type: docs
weight: 16120
url: /ru/net/aspose.email/deliverynotificationoptions/
---
## DeliveryNotificationOptions enumeration

Определяет, когда SMTP‑сервер отправляет уведомление о статусе доставки отправителю. Значения могут быть объединены.

```csharp
[Flags]
public enum DeliveryNotificationOptions
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| None | `0` | Без предпочтения; сервер решает, отправлять ли уведомление. |
| OnSuccess | `1` | Уведомлять, когда сообщение доставлено. |
| OnFailure | `2` | Уведомлять, когда доставка не удалась. |
| Delay | `4` | Уведомлять, когда доставка задерживается. |
| Never | `8000000` | Никогда не отправлять уведомление. |

### См. также

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


