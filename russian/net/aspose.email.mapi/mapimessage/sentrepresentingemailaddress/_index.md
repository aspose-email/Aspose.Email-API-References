---
title: "MapiMessage.SentRepresentingEmailAddress"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство MapiMessage. Получает или задает адрес электронной почты пользователя, от имени которого отправлено сообщение."
type: docs
weight: 290
url: /ru/net/aspose.email.mapi/mapimessage/sentrepresentingemailaddress/
---
## MapiMessage.SentRepresentingEmailAddress property

Получает или задает адрес электронной почты пользователя, от имени которого было отправлено сообщение.

```csharp
public string SentRepresentingEmailAddress { get; set; }
```

### Property Value

Электронный адрес.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Адрес недействителен. |

## Замечания

Установка адреса также обновляет поисковый ключ и EntryID этого пользователя. Установка `null` или пустой строки очищает их.

### См. также

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


