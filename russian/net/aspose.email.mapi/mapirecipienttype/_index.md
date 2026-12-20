---
title: "Перечисление MapiRecipientType"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.Mapi.MapiRecipientType. Определяет типы получателей сообщения свойства PR_RECIPIENT_TYPE"
type: docs
weight: 17620
url: /ru/net/aspose.email.mapi/mapirecipienttype/
---
## MapiRecipientType enumeration

Определяет типы получателей сообщения (свойство `PR_RECIPIENT_TYPE`).

```csharp
public enum MapiRecipientType
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| MAPI_BCC | `3` | Получатель скрытой копии (BCC). Другие получатели не видят получателей BCC. |
| MAPI_CC | `2` | Получатель копии (CC). |
| MAPI_P1 | `268435456` | Получатель не получил сообщение при предыдущей попытке; сообщение отправляется повторно. |
| MAPI_SUBMITTED | `-2147483648` | Получатель уже получил сообщение и не нуждается в нём повторно; сообщение отправляется повторно. Комбинируется с `MAPI_TO`, `MAPI_CC` или `MAPI_BCC`. |
| MAPI_TO | `1` | Основной получатель (To). |
| Unknown | `-1` | Тип неизвестен. |

### См. также

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


