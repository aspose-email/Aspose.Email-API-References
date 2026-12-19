---
title: "Aspose::Email::MailMessage::GetHtmlBodyText метод"
linktitle: "GetHtmlBodyText"
articleTitle: "GetHtmlBodyText"
second_title: "Aspose.Email for C++"
description: "Получает html‑тело сообщения в виде обычного текста."
type: docs
weight: 620
url: /ru/cpp/aspose.email/mailmessage/gethtmlbodytext/
---

## GetHtmlBodyText (1 of 2) {#gethtmlbodytext_1}

Получает html‑тело сообщения как обычный текст. Этот метод разбирает свойство HtmlBody и возвращает содержимое в виде простого текста, игнорируя html‑разметку.

**Returns:** virtual System::String Aspose::Email::

```cpp
GetHtmlBodyText(bool showUrl)
```

| Параметр | Описание |
| --- | --- |
| showUrl | Определяет необходимость отображения URL в тексте. |

---

## GetHtmlBodyText (2 of 2) {#gethtmlbodytext_2}

Получает html‑тело сообщения в виде обычного текста.

**Returns:** Result string of custom handling rendering of hyperlink.

```cpp
GetHtmlBodyText(Common::Transform::HyperlinkRenderingCallback hyperlinkRenderingCallback)
```

| Параметр | Описание |
| --- | --- |
| hyperlinkRenderingCallback | Ссылка на пользовательский метод для обработки отображения гиперссылки. |

