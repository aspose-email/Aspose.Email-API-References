---
title: "Aspose::Email::AntiSpam::SpamAnalyzer::TrainFilter метод"
linktitle: "TrainFilter"
articleTitle: "TrainFilter"
second_title: "Aspose.Email for C++"
description: "Обучается на указанных сообщениях как от спама, так и от не‑спама."
type: docs
weight: 60
url: /ru/cpp/aspose.email.antispam/spamanalyzer/trainfilter/
---

## TrainFilter (1 of 3) {#trainfilter_1}

Обучается на указанных сообщениях как от спама, так и от не‑спама.

**Returns:** void Aspose::Email::AntiSpam::

```cpp
TrainFilter(System::ArrayPtr< System::SharedPtr < MailMessage >> ham, System::ArrayPtr< System::SharedPtr < MailMessage >> spam)
```

| Параметр | Описание |
| --- | --- |
| ham | Массив объектов MailMessage, которые не являются спамом, для обучения байесовского фильтра. |
| spam | Массив объектов MailMessage, которые являются спамом, для обучения байесовского фильтра. |

---

## TrainFilter (2 of 3) {#trainfilter_2}

Изучает указанное сообщение как спам или не-спам.

**Returns:** void Aspose::Email::AntiSpam::

```cpp
TrainFilter(System::SharedPtr < MailMessage > message, bool isSpam)
```

| Параметр | Описание |
| --- | --- |
| сообщение | Ссылка на объект MailMessage, представляющий сообщение для обучения байесовского фильтра. |
| isSpam | True, если сообщение является спамом; false, если это легитимное сообщение. |

---

## TrainFilter (3 of 3) {#trainfilter_3}

Изучает указанную строку как спам или не-спам.

**Returns:** void Aspose::Email::AntiSpam::

```cpp
TrainFilter(System::String text, bool isSpam)
```

| Параметр | Описание |
| --- | --- |
| текст | Строковое значение для обучения байесовского фильтра. |
| isSpam | True если указанный текст является спамом; false если это легитимный текст. |

