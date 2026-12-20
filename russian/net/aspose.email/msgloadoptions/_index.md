---
title: "Класс MsgLoadOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.MsgLoadOptions. Предоставляет параметры для управления тем, как экземпляры MailMessage загружаются из формата MSG. Этот класс позволяет настраивать поведение загрузки файлов Outlook MSG, включая обработку вложений TNEF, сохранение тела RTF, сохранение адресов электронной почты и настройку тайм‑аута."
type: docs
weight: 18250
url: /ru/net/aspose.email/msgloadoptions/
---
## MsgLoadOptions class

Предоставляет параметры для управления тем, как экземпляры [`MailMessage`](../mailmessage/) загружаются из формата MSG. Этот класс позволяет настраивать поведение загрузки файлов Outlook MSG, включая обработку вложений TNEF, сохранение тела RTF, сохранение адресов электронной почты и настройку тайм‑аута.

```csharp
public class MsgLoadOptions : LoadOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MsgLoadOptions](msgloadoptions/)() | Инициализирует новый экземпляр класса `MsgLoadOptions` с параметрами по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [DeferAttachmentContent](../../aspose.email/msgloadoptions/deferattachmentcontent/) { get; set; } | Получает или задает значение, указывающее, читается ли содержимое вложения по требованию вместо загрузки в память во время загрузки сообщения. Значение по умолчанию — false. |
| [DeferralThreshold](../../aspose.email/msgloadoptions/deferralthreshold/) { get; set; } | Получает или задает размер в байтах, от которого применяется [`DeferAttachmentContent`](./deferattachmentcontent/); более мелкие вложения всегда загружаются сразу. Значение по умолчанию — 4096. |
| [KeepOriginalEmailAddresses](../../aspose.email/msgloadoptions/keeporiginalemailaddresses/) { get; set; } | Получает или задает значение, указывающее, берутся ли адреса отправителя и получателя из транспортных заголовков сообщения без изменений. Когда `false` (по умолчанию), они восстанавливаются из MAPI‑свойств сообщения. |
| [MessageFormat](../../aspose.email/loadoptions/messageformat/) { get; } | Возвращает формат, который загружает этот объект параметров, определяемый его классом: EML, MSG, MHTML, HTML и т.д. |
| [PreferredTextEncoding](../../aspose.email/loadoptions/preferredtextencoding/) { get; set; } | Получает или задает кодировку, используемую для темы и тела сообщения независимо от того, что указано в сообщении. По умолчанию `null`: используется объявленная кодировка. |
| [PreserveEmbeddedMessageFormat](../../aspose.email/loadoptions/preserveembeddedmessageformat/) { get; set; } | Получает или задает значение, указывающее, сохраняют ли вложенные сообщения свой оригинальный формат (EML или MSG) при загрузке. По умолчанию `false`. |
| [PreserveRtfContent](../../aspose.email/msgloadoptions/preservertfcontent/) { get; set; } | Получает или задает значение, указывающее, сохраняется ли тело RTF файла MSG в загруженном сообщении. Значение по умолчанию — `false`. |
| [PreserveTnefAttachments](../../aspose.email/msgloadoptions/preservetnefattachments/) { get; set; } | Получает или задает значение, указывающее, сохраняется ли вложение TNEF (winmail.dat) в исходном виде вместо декодирования в его файлы. Значение по умолчанию — `false`. |
| [RemoveSignature](../../aspose.email/loadoptions/removesignature/) { get; set; } | Получает или задает значение, указывающее, удаляется ли цифровая подпись из подписанного сообщения во время загрузки. |
| [Timeout](../../aspose.email/msgloadoptions/timeout/) { get; set; } | Получает или задает предельное время в миллисекундах для форматирования тела во время конвертации. Значение по умолчанию — 3000 (3 секунды). |

## События

| Имя | Описание |
| --- | --- |
| event [TimeoutReached](../../aspose.email/msgloadoptions/timeoutreached/) | Происходит, когда форматирование тела занимает больше времени, чем [`Timeout`](./timeout/). |

## Замечания

Используйте этот класс вместе с [`Load`](../mailmessage/load/) для загрузки файлов Outlook MSG и управления различными параметрами загрузки. MSG — это родной формат сообщений Outlook и может содержать различные специфические для Outlook функции. Свойство [`PreserveTnefAttachments`](./preservetnefattachments/) управляет обработкой TNEF, [`PreserveRtfContent`](./preservertfcontent/) сохраняет форматирование тела RTF, а [`Timeout`](./timeout/) ограничивает время конвертации.

## Примеры

В следующем примере показано, как использовать MsgLoadOptions для загрузки файла Outlook MSG с пользовательскими настройками.

[C#]

```csharp
// Создайте параметры загрузки MSG с пользовательскими настройками
var loadOptions = new MsgLoadOptions()
{
    PreserveTnefAttachments = true,
    PreserveRtfContent = true,
    KeepOriginalEmailAddresses = true,
    Timeout = 5000
};

// Обработайте событие тайм‑аута
loadOptions.TimeoutReached += (sender, e) =>
{
    Console.WriteLine("Message loading timed out");
};

// Загрузите файл MSG с пользовательскими параметрами
using (MailMessage message = MailMessage.Load("message.msg", loadOptions))
{
    // Преобразовать в формат EML
    message.Save("output.eml", SaveOptions.DefaultEml);
}
```

[Visual Basic]

```csharp
' Create MSG load options with custom settings
Dim loadOptions As New MsgLoadOptions() With {
    .PreserveTnefAttachments = True,
    .PreserveRtfContent = True,
    .KeepOriginalEmailAddresses = True,
    .Timeout = 5000
}

' Handle timeout event
AddHandler loadOptions.TimeoutReached, Sub(sender, e)
                                            Console.WriteLine("Message loading timed out")
                                        End Sub

' Load MSG file with custom options
Using message As MailMessage = MailMessage.Load("message.msg", loadOptions)
    ' Convert to EML format
    message.Save("output.eml", SaveOptions.DefaultEml)
End Using
```

### См. также

* class [LoadOptions](../loadoptions/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


