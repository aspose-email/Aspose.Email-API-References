---
title: "Класс MhtSaveOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.MhtSaveOptions. Предоставляет параметры для управления тем, как экземпляры MailMessage сохраняются в формат MHTML. Этот класс позволяет настраивать форматирование вывода MHTML, обработку вложений, сохранение заголовков и поведение рендеринга ресурсов при преобразовании электронных сообщений в файлы MHTML MIME HTML."
type: docs
weight: 18080
url: /ru/net/aspose.email/mhtsaveoptions/
---
## MhtSaveOptions class

Предоставляет параметры для управления тем, как экземпляры [`MailMessage`](../mailmessage/) сохраняются в формате MHTML. Этот класс позволяет настраивать форматирование вывода MHTML, обработку вложений, сохранение заголовков и поведение рендеринга ресурсов при преобразовании электронных сообщений в файлы MHTML (MIME HTML).

```csharp
public class MhtSaveOptions : HeadersFormattingOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MhtSaveOptions](mhtsaveoptions/)() | Инициализирует новый экземпляр класса `MhtSaveOptions` с параметрами по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [AfterHeadersFormat](../../aspose.email/headersformattingoptions/afterheadersformat/) { get; set; } | Получает или задает HTML, записываемый после блока заголовков. |
| [BeforeHeadersFormat](../../aspose.email/headersformattingoptions/beforeheadersformat/) { get; set; } | Получает или задает HTML, записываемый перед блоком заголовков. |
| [CheckBodyContentEncoding](../../aspose.email/mhtsaveoptions/checkbodycontentencoding/) { get; set; } | Получает или задает значение, указывающее, проверяется ли кодировка тела HTML перед сохранением. По умолчанию `false`. |
| [CssStyles](../../aspose.email/headersformattingoptions/cssstyles/) { get; set; } | Получает или задает дополнительные стили CSS, добавляемые к выводу. |
| [CustomProgressHandler](../../aspose.email/saveoptions/customprogresshandler/) { get; set; } | Получает или задает обработчик, вызываемый по мере выполнения сохранения. |
| [DefaultHeaderFormat](../../aspose.email/headersformattingoptions/defaultheaderformat/) { get; set; } | Получает или задает HTML‑формат строки заголовка, из которого формируется шаблон каждого заголовка в [`FormatTemplates`](../headersformattingoptions/formattemplates/); `{0}` обозначает имя заголовка. |
| [DefaultPageHeaderFormat](../../aspose.email/headersformattingoptions/defaultpageheaderformat/) { get; set; } | Получает или задает HTML‑формат заголовка страницы. |
| [ExtractHTMLBodyResourcesAsAttachments](../../aspose.email/headersformattingoptions/extracthtmlbodyresourcesasattachments/) { get; set; } | Получает или задает значение, указывающее, записываются ли ресурсы тела HTML, такие как изображения, также в виде вложений. По умолчанию `false`. |
| [FormatTemplates](../../aspose.email/headersformattingoptions/formattemplates/) { get; } | Возвращает форматы отдельных заголовков, ключами которых являются имена из [`MhtTemplateName`](../mhttemplatename/). |
| [MailMessageSaveType](../../aspose.email/saveoptions/mailmessagesavetype/) { get; set; } | Получает или задает формат, в который сохраняются параметры. |
| [MhtFormatOptions](../../aspose.email/mhtsaveoptions/mhtformatoptions/) { get; set; } | Gets or sets options for the MHTML output. The default is `MhtFormatOptions.WriteHeader | MhtFormatOptions.WriteOutlineAttachments`. |
| [PreserveOriginalBoundaries](../../aspose.email/mhtsaveoptions/preserveoriginalboundaries/) { get; set; } | Получает или задает значение, указывающее, сохраняются ли границы MIME оригинального сообщения. Значение по умолчанию — `false`. |
| [PreserveOriginalDate](../../aspose.email/mhtsaveoptions/preserveoriginaldate/) { get; set; } | Получает или задает значение, указывающее, сохраняется ли оригинальная дата сообщения. Значение по умолчанию — `true`. |
| [RenderedContactFields](../../aspose.email/headersformattingoptions/renderedcontactfields/) { get; set; } | Получает или задает группы полей контакта, записываемые для контакта. По умолчанию `ContactFieldsSet.AllExisting`. |
| [RenderingHeaders](../../aspose.email/headersformattingoptions/renderingheaders/) { get; } | Получает заголовки, записываемые в вывод, в порядке, как имена из [`MhtTemplateName`](../mhttemplatename/). По умолчанию: From, Sent, To, Cc, Bcc, Subject, Attachments, Importance и Categories. |
| [SaveAllHeaders](../../aspose.email/mhtsaveoptions/saveallheaders/) { get; set; } | Получает или задает значение, указывающее, записываются ли все заголовки сообщения в вывод. Значение по умолчанию — `false`. |
| [SaveAttachments](../../aspose.email/mhtsaveoptions/saveattachments/) { get; set; } | Получает или задает значение, указывающее, сохраняются ли вложения в файл MHTML. |
| [SavedHeaders](../../aspose.email/mhtsaveoptions/savedheaders/) { get; } | Получает заголовки сообщения, которые сохраняются в MIME‑заголовках файла MHTML; остальные отбрасываются. Список пуст по умолчанию. |
| [SkipInlineImages](../../aspose.email/mhtsaveoptions/skipinlineimages/) { get; set; } | Получает или задает значение, указывающее, исключаются ли встроенные изображения из вывода. Значение по умолчанию — `false`. |
| [Timeout](../../aspose.email/headersformattingoptions/timeout/) { get; set; } | Получает или задает ограничение времени в миллисекундах для форматирования сообщения. По умолчанию 3000 (3 секунды). |

## События

| Имя | Описание |
| --- | --- |
| event [ResourceHtmlRendering](../../aspose.email/headersformattingoptions/resourcehtmlrendering/) | Событие происходит для каждого вложения, отрисованного в HTML; задайте свойства аргументов события, чтобы предоставить содержимое, файл или подпись для него. |
| event [TimeoutReached](../../aspose.email/headersformattingoptions/timeoutreached/) | Событие происходит, когда форматирование сообщения занимает больше времени, чем [`Timeout`](../headersformattingoptions/timeout/). |

## Замечания

Используйте этот класс с [`Save`](../mailmessage/save/) для сохранения сообщений в формате MHTML. MHTML — это формат архива веб‑страницы, который объединяет HTML‑содержимое и встроенные ресурсы в один файл. Свойство [`MhtFormatOptions`](./mhtformatoptions/) управляет параметрами форматирования, [`SaveAttachments`](./saveattachments/) определяет, включаются ли вложения, а [`SavedHeaders`](./savedheaders/) позволяет указать пользовательские заголовки, которые следует включить в вывод.

## Примеры

В следующем примере показано, как сохранить MailMessage в формате MHTML.

[C#]

```csharp
var eml = MailMessage.Load("Message.eml");
eml.Save("target.mthml", SaveOptions.DefaultMhtml);
```

[Visual Basic]

```csharp
Dim eml = MailMessage.Load("Message.eml")
eml.Save("target.mthml", SaveOptions.DefaultMhtml)
```

### См. также

* class [HeadersFormattingOptions](../headersformattingoptions/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


