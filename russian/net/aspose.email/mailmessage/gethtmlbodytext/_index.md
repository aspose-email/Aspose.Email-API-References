---
title: "MailMessage.GetHtmlBodyText"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MailMessage. Возвращает текст HTML‑тела без разметки"
type: docs
weight: 510
url: /ru/net/aspose.email/mailmessage/gethtmlbodytext/
---
## GetHtmlBodyText(bool) {#gethtmlbodytext_1}

Получает текст HTML‑тела без разметки.

```csharp
public virtual string GetHtmlBodyText(bool showUrl)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| showUrl | Boolean | `true` для записи URL гиперссылок после их текста. |

### Возвращаемое значение

Текст HTML‑тела.

## Примеры

Следующий пример показывает, как получить HTML‑тело электронного сообщения в виде обычного текста.

[C#]

```csharp
var eml = MailMessage.Load("HtmlWithUrlSample.eml");
var bodyWithUrl = eml.GetHtmlBodyText(true);// body will contain URL
var bodyWithoutUrl = eml.GetHtmlBodyText(false);// body will not contain URL

Console.WriteLine($@"Body with URL: {bodyWithUrl}");
Console.WriteLine($@"Body without URL: {bodyWithoutUrl}");
```

[Visual Basic]

```csharp
Dim eml = MailMessage.Load("HtmlWithUrlSample.eml")
Dim bodyWithUrl = eml.GetHtmlBodyText(True)
Dim bodyWithoutUrl = eml.GetHtmlBodyText(False)

Console.WriteLine($"Body with URL: {bodyWithUrl}")
Console.WriteLine($"Body without URL: {bodyWithoutUrl}")
```

### См. также

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## GetHtmlBodyText(HyperlinkRenderingCallback) {#gethtmlbodytext}

Получает текст HTML‑тела без разметки, отображая гиперссылки с помощью пользовательского метода.

```csharp
public virtual string GetHtmlBodyText(HyperlinkRenderingCallback hyperlinkRenderingCallback)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| hyperlinkRenderingCallback | HyperlinkRenderingCallback | Метод, который отображает каждую гиперссылку как текст. |

### Возвращаемое значение

Текст HTML‑тела.

### См. также

* delegate [HyperlinkRenderingCallback](../../hyperlinkrenderingcallback/)
* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)


