---
title: "Класс HeadersFormattingOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.HeadersFormattingOptions. Базовый класс параметров сохранения сообщения в HTML или MHTML, определяющий форматирование отображаемых заголовков и способ рендеринга встроенных ресурсов."
type: docs
weight: 16390
url: /ru/net/aspose.email/headersformattingoptions/
---
## HeadersFormattingOptions class

Базовый класс параметров сохранения сообщения в HTML или MHTML: как форматируются заголовки, какие из них отображаются и как визуализируются встроенные ресурсы.

```csharp
public abstract class HeadersFormattingOptions : SaveOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [HeadersFormattingOptions](headersformattingoptions/)() | Инициализирует новый экземпляр класса `HeadersFormattingOptions`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [AfterHeadersFormat](../../aspose.email/headersformattingoptions/afterheadersformat/) { get; set; } | Получает или задает HTML, записываемый после блока заголовков. |
| [BeforeHeadersFormat](../../aspose.email/headersformattingoptions/beforeheadersformat/) { get; set; } | Получает или задает HTML, записываемый перед блоком заголовков. |
| [CssStyles](../../aspose.email/headersformattingoptions/cssstyles/) { get; set; } | Получает или задает дополнительные стили CSS, добавляемые к выводу. |
| [CustomProgressHandler](../../aspose.email/saveoptions/customprogresshandler/) { get; set; } | Получает или задает обработчик, вызываемый по мере выполнения сохранения. |
| [DefaultHeaderFormat](../../aspose.email/headersformattingoptions/defaultheaderformat/) { get; set; } | Получает или задает HTML‑формат строки заголовка, из которого формируется шаблон каждого заголовка в [`FormatTemplates`](./formattemplates/); `{0}` обозначает имя заголовка. |
| [DefaultPageHeaderFormat](../../aspose.email/headersformattingoptions/defaultpageheaderformat/) { get; set; } | Получает или задает HTML‑формат заголовка страницы. |
| [ExtractHTMLBodyResourcesAsAttachments](../../aspose.email/headersformattingoptions/extracthtmlbodyresourcesasattachments/) { get; set; } | Получает или задает значение, указывающее, записываются ли ресурсы тела HTML, такие как изображения, также в виде вложений. По умолчанию `false`. |
| [FormatTemplates](../../aspose.email/headersformattingoptions/formattemplates/) { get; } | Возвращает форматы отдельных заголовков, ключами которых являются имена из [`MhtTemplateName`](../mhttemplatename/). |
| [MailMessageSaveType](../../aspose.email/saveoptions/mailmessagesavetype/) { get; set; } | Получает или задает формат, в который сохраняются параметры. |
| [RenderedContactFields](../../aspose.email/headersformattingoptions/renderedcontactfields/) { get; set; } | Получает или задает группы полей контакта, записываемые для контакта. По умолчанию `ContactFieldsSet.AllExisting`. |
| [RenderingHeaders](../../aspose.email/headersformattingoptions/renderingheaders/) { get; } | Получает заголовки, записываемые в вывод, в порядке, как имена из [`MhtTemplateName`](../mhttemplatename/). По умолчанию: From, Sent, To, Cc, Bcc, Subject, Attachments, Importance и Categories. |
| [Timeout](../../aspose.email/headersformattingoptions/timeout/) { get; set; } | Получает или задает ограничение времени в миллисекундах для форматирования сообщения. По умолчанию 3000 (3 секунды). |

## События

| Имя | Описание |
| --- | --- |
| event [ResourceHtmlRendering](../../aspose.email/headersformattingoptions/resourcehtmlrendering/) | Событие происходит для каждого вложения, отрисованного в HTML; задайте свойства аргументов события, чтобы предоставить содержимое, файл или подпись для него. |
| event [TimeoutReached](../../aspose.email/headersformattingoptions/timeoutreached/) | Происходит, когда форматирование сообщения занимает больше времени, чем [`Timeout`](./timeout/). |

## Замечания

Используйте [`HtmlSaveOptions`](../htmlsaveoptions/) или [`MhtSaveOptions`](../mhtsaveoptions/).

### См. также

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


