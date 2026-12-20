---
title: "Класс HtmlSaveOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.HtmlSaveOptions. Предоставляет параметры для управления тем, как экземпляры MailMessage сохраняются в формате HTML. Этот класс позволяет настраивать форматирование вывода HTML, режимы рендеринга ресурсов и поведение кодировки при преобразовании электронных сообщений в HTML‑файлы"
type: docs
weight: 16420
url: /ru/net/aspose.email/htmlsaveoptions/
---
## HtmlSaveOptions class

Предоставляет параметры для управления тем, как экземпляры [`MailMessage`](../mailmessage/) сохраняются в формате HTML. Этот класс позволяет настраивать форматирование вывода HTML, режимы рендеринга ресурсов и поведение кодировки при преобразовании электронных сообщений в HTML‑файлы.

```csharp
public class HtmlSaveOptions : HeadersFormattingOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [HtmlSaveOptions](htmlsaveoptions/)() | Инициализирует новый экземпляр класса `HtmlSaveOptions` с параметрами по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [AfterHeadersFormat](../../aspose.email/headersformattingoptions/afterheadersformat/) { get; set; } | Получает или задает HTML, записываемый после блока заголовков. |
| [BeforeHeadersFormat](../../aspose.email/headersformattingoptions/beforeheadersformat/) { get; set; } | Получает или задает HTML, записываемый перед блоком заголовков. |
| [CheckBodyContentEncoding](../../aspose.email/htmlsaveoptions/checkbodycontentencoding/) { get; set; } | Получает или задает значение, указывающее, проверяется ли кодировка тела HTML перед сохранением. По умолчанию `false`. |
| [CssStyles](../../aspose.email/headersformattingoptions/cssstyles/) { get; set; } | Получает или задает дополнительные стили CSS, добавляемые к выводу. |
| [CustomProgressHandler](../../aspose.email/saveoptions/customprogresshandler/) { get; set; } | Получает или задает обработчик, вызываемый по мере выполнения сохранения. |
| [DefaultHeaderFormat](../../aspose.email/headersformattingoptions/defaultheaderformat/) { get; set; } | Получает или задает HTML‑формат строки заголовка, из которого формируется шаблон каждого заголовка в [`FormatTemplates`](../headersformattingoptions/formattemplates/); `{0}` обозначает имя заголовка. |
| [DefaultPageHeaderFormat](../../aspose.email/headersformattingoptions/defaultpageheaderformat/) { get; set; } | Получает или задает HTML‑формат заголовка страницы. |
| [ExtractHTMLBodyResourcesAsAttachments](../../aspose.email/headersformattingoptions/extracthtmlbodyresourcesasattachments/) { get; set; } | Получает или задает значение, указывающее, записываются ли ресурсы тела HTML, такие как изображения, также в виде вложений. По умолчанию `false`. |
| [FormatTemplates](../../aspose.email/headersformattingoptions/formattemplates/) { get; } | Возвращает форматы отдельных заголовков, ключами которых являются имена из [`MhtTemplateName`](../mhttemplatename/). |
| [HtmlFormatOptions](../../aspose.email/htmlsaveoptions/htmlformatoptions/) { get; set; } | Получает или задает параметры вывода HTML, например, записываются ли заголовки. По умолчанию `HtmlFormatOptions.None`. |
| [MailMessageSaveType](../../aspose.email/saveoptions/mailmessagesavetype/) { get; set; } | Получает или задает формат, в который сохраняются параметры. |
| [RenderedContactFields](../../aspose.email/headersformattingoptions/renderedcontactfields/) { get; set; } | Получает или задает группы полей контакта, записываемые для контакта. По умолчанию `ContactFieldsSet.AllExisting`. |
| [RenderingHeaders](../../aspose.email/headersformattingoptions/renderingheaders/) { get; } | Получает заголовки, записываемые в вывод, в порядке, как имена из [`MhtTemplateName`](../mhttemplatename/). По умолчанию: From, Sent, To, Cc, Bcc, Subject, Attachments, Importance и Categories. |
| [ResourceRenderingMode](../../aspose.email/htmlsaveoptions/resourcerenderingmode/) { get; set; } | Получает или задает способ отображения вложений и других ресурсов в HTML. По умолчанию `ResourceRenderingMode.EmbedIntoHtml`. |
| [Timeout](../../aspose.email/headersformattingoptions/timeout/) { get; set; } | Получает или задает ограничение времени в миллисекундах для форматирования сообщения. По умолчанию 3000 (3 секунды). |
| [UseRelativePathToResources](../../aspose.email/htmlsaveoptions/userelativepathtoresources/) { get; set; } | Получает или задает значение, указывающее, ссылается ли HTML на ресурсы, сохранённые в файлы относительными путями вместо абсолютных. По умолчанию `false`. |

## События

| Имя | Описание |
| --- | --- |
| event [ResourceHtmlRendering](../../aspose.email/headersformattingoptions/resourcehtmlrendering/) | Событие происходит для каждого вложения, отрисованного в HTML; задайте свойства аргументов события, чтобы предоставить содержимое, файл или подпись для него. |
| event [TimeoutReached](../../aspose.email/headersformattingoptions/timeoutreached/) | Событие происходит, когда форматирование сообщения занимает больше времени, чем [`Timeout`](../headersformattingoptions/timeout/). |

## Замечания

Используйте этот класс с [`Save`](../mailmessage/save/) для сохранения сообщений в формате HTML. Свойство [`HtmlFormatOptions`](./htmlformatoptions/) управляет параметрами форматирования HTML, а [`ResourceRenderingMode`](./resourcerenderingmode/) определяет, как обрабатываются встроенные ресурсы (изображения, вложения) — либо внедряются непосредственно в HTML, либо сохраняются как отдельные файлы.

## Примеры

В этом примере сообщение сохраняется в HTML с заголовками и изображениями в отдельной папке.

[C#]

```csharp
var msg = MailMessage.Load("message.eml");

var options = new HtmlSaveOptions
{
    HtmlFormatOptions = HtmlFormatOptions.WriteHeader | HtmlFormatOptions.WriteCompleteEmailAddress,
    // ресурсы помещаются в папку "message_files" рядом с HTML‑файлом
    ResourceRenderingMode = ResourceRenderingMode.SaveToFile,
    UseRelativePathToResources = true
};

msg.Save("message.html", options);
```

[Visual Basic]

```csharp
Dim msg = MailMessage.Load("message.eml")

Dim options = New HtmlSaveOptions With {
    .HtmlFormatOptions = HtmlFormatOptions.WriteHeader Or HtmlFormatOptions.WriteCompleteEmailAddress,
    .ResourceRenderingMode = ResourceRenderingMode.SaveToFile,
    .UseRelativePathToResources = True
}

' the resources go to the "message_files" folder next to the HTML file
msg.Save("message.html", options)
```

### См. также

* class [HeadersFormattingOptions](../headersformattingoptions/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


