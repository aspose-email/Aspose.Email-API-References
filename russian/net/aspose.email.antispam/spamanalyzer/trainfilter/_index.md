---
title: "SpamAnalyzer.TrainFilter"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод SpamAnalyzer. Обучается на указанных сообщениях, являющихся спамом или не‑спамом."
type: docs
weight: 60
url: /ru/net/aspose.email.antispam/spamanalyzer/trainfilter/
---
## TrainFilter(MailMessage[], MailMessage[]) {#trainfilter_1}

Обучается на указанных сообщениях как от спам‑источника или не‑спам‑источника.

```csharp
public void TrainFilter(MailMessage[] ham, MailMessage[] spam)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| ham | MailMessage[] | Массив объектов MailMessage, которые являются не‑спамом для обучения байесовского фильтра. |
| spam | MailMessage[] | Массив объектов MailMessage, которые являются спамом для обучения байесовского фильтра. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Если *ham* или *spam* равны null. |

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SpamAnalyzer](../)
* namespace [Aspose.Email.AntiSpam](../../spamanalyzer/)
* assembly [Aspose.Email](../../../)

---

## TrainFilter(MailMessage, bool) {#trainfilter}

Обучается на указанном сообщении как от спам‑источника или не‑спам‑источника.

```csharp
public void TrainFilter(MailMessage message, bool isSpam)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MailMessage | Ссылка на объект MailMessage, представляющий сообщение для обучения байесовского фильтра. |
| isSpam | Boolean | True, если сообщение является спамом; false, если это легитимное сообщение. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Если *message* равен null. |

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SpamAnalyzer](../)
* namespace [Aspose.Email.AntiSpam](../../spamanalyzer/)
* assembly [Aspose.Email](../../../)

---

## TrainFilter(string, bool) {#trainfilter_2}

Обучается на указанной строке как от спам‑источника или не‑спам‑источника.

```csharp
public void TrainFilter(string text, bool isSpam)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| text | String | Строковое значение для обучения байесовского фильтра. |
| isSpam | Boolean | True, если указанный текст является спамом; false, если это легитимный текст. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Если *text* равен null. |

### См. также

* class [SpamAnalyzer](../)
* namespace [Aspose.Email.AntiSpam](../../spamanalyzer/)
* assembly [Aspose.Email](../../../)


