---
title: "Класс SpamAnalyzer"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.AntiSpam.SpamAnalyzer class. Класс, позволяющий приложениям обнаруживать спам‑сообщения с помощью самообучающегося байесовского фильтра"
type: docs
weight: 230
url: /ru/net/aspose.email.antispam/spamanalyzer/
---
## SpamAnalyzer class

Класс, позволяющий приложениям обнаруживать спам‑письма с помощью самообучающегося байесовского фильтра.

```csharp
public class SpamAnalyzer
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [SpamAnalyzer](spamanalyzer/#constructor)() | Инициализируйте новый экземпляр класса `SpamAnalyzer`. |
| [SpamAnalyzer](spamanalyzer/#constructor_1)(Stream) | Инициализируйте новый экземпляр класса `SpamAnalyzer`. |
| [SpamAnalyzer](spamanalyzer/#constructor_2)(string) | Инициализируйте новый экземпляр класса `SpamAnalyzer`. |

## Методы

| Имя | Описание |
| --- | --- |
| [LoadDatabase](../../aspose.email.antispam/spamanalyzer/loaddatabase/#loaddatabase)(Stream) | Загружает Байесовскую базу данных из потока. |
| [LoadDatabase](../../aspose.email.antispam/spamanalyzer/loaddatabase/#loaddatabase_1)(string) | Загружает Байесовскую базу данных из файла. |
| [Reset](../../aspose.email.antispam/spamanalyzer/reset/)() | Очищает всю статистику (Байесовская база данных). |
| [SaveDatabase](../../aspose.email.antispam/spamanalyzer/savedatabase/#savedatabase)(Stream) | Сохраняет Байесовскую базу данных в поток. |
| [SaveDatabase](../../aspose.email.antispam/spamanalyzer/savedatabase/#savedatabase_1)(string) | Сохраняет Байесовскую базу данных в файл. |
| [Test](../../aspose.email.antispam/spamanalyzer/test/)(MailMessage) | Анализирует сообщение и возвращает вероятность того, что сообщение является спамом. |
| [TrainFilter](../../aspose.email.antispam/spamanalyzer/trainfilter/#trainfilter)(MailMessage, bool) | Обучается на указанном сообщении как от спам‑источника или не‑спам‑источника. |
| [TrainFilter](../../aspose.email.antispam/spamanalyzer/trainfilter/#trainfilter_1)(MailMessage[], MailMessage[]) | Обучается на указанных сообщениях как от спам‑источника или не‑спам‑источника. |
| [TrainFilter](../../aspose.email.antispam/spamanalyzer/trainfilter/#trainfilter_2)(string, bool) | Обучается на указанной строке как от спам‑источника или не‑спам‑источника. |

### См. также

* namespace [Aspose.Email.AntiSpam](../../aspose.email.antispam/)
* assembly [Aspose.Email](../../)


