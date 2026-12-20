---
title: "MapiMessage.SenderSmtpAddress"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство MapiMessage. Получает или задает SMTP-адрес отправителя"
type: docs
weight: 270
url: /ru/net/aspose.email.mapi/mapimessage/sendersmtpaddress/
---
## MapiMessage.SenderSmtpAddress property

Получает или задает SMTP-адрес отправителя.

```csharp
public string SenderSmtpAddress { get; set; }
```

### Property Value

SMTP-адрес отправителя.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Адрес недействителен. |

## Замечания

Используйте это свойство, когда адрес отправителя имеет другой тип, например адрес Exchange (`EX`). Установка адреса также обновляет поисковый ключ и EntryID отправителя; установка `null` или пустой строки очищает их.

### См. также

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


