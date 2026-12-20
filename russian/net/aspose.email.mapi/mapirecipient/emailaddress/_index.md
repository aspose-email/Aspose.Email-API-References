---
title: "MapiRecipient.EmailAddress"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство MapiRecipient. Получает или задает адрес электронной почты получателя в формате SMTP"
type: docs
weight: 40
url: /ru/net/aspose.email.mapi/mapirecipient/emailaddress/
---
## MapiRecipient.EmailAddress property

Получает или задаёт адрес электронной почты получателя в форме SMTP.

```csharp
public string EmailAddress { get; set; }
```

### Property Value

Электронный адрес.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Значение равно `null` или пусто. |
| ArgumentException | Адрес недействителен. |

## Замечания

Для получателя Exchange (`EX`) возвращается SMTP‑адрес, полученный из `PR_SMTP_ADDRESS`. Установка адреса также обновляет поисковый ключ и EntryID получателя.

### См. также

* class [MapiRecipient](../)
* namespace [Aspose.Email.Mapi](../../mapirecipient/)
* assembly [Aspose.Email](../../../)


