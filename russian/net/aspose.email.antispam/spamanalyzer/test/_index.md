---
title: "SpamAnalyzer.Test"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод SpamAnalyzer. Анализирует сообщение и возвращает вероятность того, что сообщение является спамом"
type: docs
weight: 50
url: /ru/net/aspose.email.antispam/spamanalyzer/test/
---
## SpamAnalyzer.Test method

Анализирует сообщение и возвращает вероятность того, что сообщение является спамом.

```csharp
public double Test(MailMessage message)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MailMessage | MailMessage для тестирования вероятности того, что сообщение является спамом. |

### Возвращаемое значение

Дробное значение в диапазоне 0-1, где 0 соответствует "определенно не спам" (0% вероятности спама), а 1 соответствует "определенно спам" (100% вероятности спама).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Если *message* равен null. |

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SpamAnalyzer](../)
* namespace [Aspose.Email.AntiSpam](../../spamanalyzer/)
* assembly [Aspose.Email](../../../)


