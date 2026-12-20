---
title: "Класс MapiConversionOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MapiConversionOptions. Параметры, определяющие, как MailMessage преобразуется в MapiMessage"
type: docs
weight: 17290
url: /ru/net/aspose.email.mapi/mapiconversionoptions/
---
## MapiConversionOptions class

Параметры, определяющие, как [`MailMessage`](../../aspose.email/mailmessage/) преобразуется в [`MapiMessage`](../mapimessage/).

```csharp
public class MapiConversionOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiConversionOptions](mapiconversionoptions/#constructor)() | Инициализирует новый экземпляр класса `MapiConversionOptions`, который создает ANSI‑сообщение. |
| [MapiConversionOptions](mapiconversionoptions/#constructor_1)(OutlookMessageFormat) | Инициализирует новый экземпляр класса `MapiConversionOptions`, который создает сообщение в указанном формате. |

## Свойства

| Имя | Описание |
| --- | --- |
| static [ASCIIFormat](../../aspose.email.mapi/mapiconversionoptions/asciiformat/) { get; } | Получает новые параметры, которые создают сообщение в формате ANSI (8‑бит). |
| static [UnicodeFormat](../../aspose.email.mapi/mapiconversionoptions/unicodeformat/) { get; } | Получает новые параметры, которые создают сообщение в формате Unicode. |
| [CustomProgressHandler](../../aspose.email.mapi/mapiconversionoptions/customprogresshandler/) { get; set; } | Получает или задает обработчик, который вызывается по мере выполнения конвертации. |
| [ForcedRtfBodyForAppointment](../../aspose.email.mapi/mapiconversionoptions/forcedrtfbodyforappointment/) { get; set; } | Получает или задает значение, указывающее, будет ли у встречи или запроса на встречу тело RTF, построенное из тела исходного сообщения. По умолчанию `false`. |
| [Format](../../aspose.email.mapi/mapiconversionoptions/format/) { get; set; } | Получает или задает формат результирующего сообщения: Unicode или ANSI. По умолчанию ANSI. |
| [PreserveEmbeddedMessageFormat](../../aspose.email.mapi/mapiconversionoptions/preserveembeddedmessageformat/) { get; set; } | Получает или задает значение, указывающее, остаются ли вложенные сообщения в формате EML вместо конвертации в MSG. По умолчанию `false`. |
| [PreserveEmptyDates](../../aspose.email.mapi/mapiconversionoptions/preserveemptydates/) { get; set; } | Получает или задает значение, указывающее, оставляются ли даты создания и изменения неустановленными. Когда `false` (по умолчанию), обе даты устанавливаются временем конвертации. |
| [PreserveOriginalAddresses](../../aspose.email.mapi/mapiconversionoptions/preserveoriginaladdresses/) { get; set; } | Получает или задает значение, указывающее, сохраняются ли адреса точно как в исходном сообщении, без проверки. По умолчанию `false`. |
| [PreserveOriginalDates](../../aspose.email.mapi/mapiconversionoptions/preserveoriginaldates/) { get; set; } | Получает или задает значение, указывающее, сохраняется ли дата отправки исходного сообщения. Когда `false`, используется время конвертации. По умолчанию `true`. |
| [RemoveSignature](../../aspose.email.mapi/mapiconversionoptions/removesignature/) { get; set; } | Получает или задает значение, указывающее, удаляется ли цифровая подпись из подписанного сообщения во время конвертации. |
| [UseBodyCompression](../../aspose.email.mapi/mapiconversionoptions/usebodycompression/) { get; set; } | Получает или задает значение, указывающее, хранится ли тело RTF сжатым. По умолчанию `false`. |

## Замечания

Передайте экземпляр в [`FromMailMessage`](../mapimessage/frommailmessage/). [`UnicodeFormat`](./unicodeformat/) и [`ASCIIFormat`](./asciiformat/) возвращают готовые параметры для двух форматов MSG.

## Примеры

В этом примере файл EML конвертируется в Unicode MSG, сохраняя оригинальные даты.

[C#]

```csharp
var eml = MailMessage.Load("message.eml");

var options = MapiConversionOptions.UnicodeFormat;
options.PreserveOriginalDates = true;

using (MapiMessage msg = MapiMessage.FromMailMessage(eml, options))
{
    msg.Save("message.msg");
}
```

[Visual Basic]

```csharp
Dim eml = MailMessage.Load("message.eml")

Dim options = MapiConversionOptions.UnicodeFormat
options.PreserveOriginalDates = True

Using msg As MapiMessage = MapiMessage.FromMailMessage(eml, options)
    msg.Save("message.msg")
End Using
```

### См. также

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


