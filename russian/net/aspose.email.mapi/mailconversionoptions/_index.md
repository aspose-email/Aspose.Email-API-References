---
title: "Класс MailConversionOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MailConversionOptions. Параметры, контролирующие, как MapiMessage преобразуется в MailMessage"
type: docs
weight: 16780
url: /ru/net/aspose.email.mapi/mailconversionoptions/
---
## MailConversionOptions class

Параметры, контролирующие, как [`MapiMessage`](../mapimessage/) преобразуется в [`MailMessage`](../../aspose.email/mailmessage/).

```csharp
public class MailConversionOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MailConversionOptions](mailconversionoptions/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [ConvertAsTnef](../../aspose.email.mapi/mailconversionoptions/convertastnef/) { get; set; } | Получает или задает значение, указывающее, включено ли MAPI‑сообщение как вложение TNEF (winmail.dat) в результирующее MailMessage, чтобы сохранить данные, специфичные для Outlook. По умолчанию `false`. |
| [KeepOriginalEmailAddresses](../../aspose.email.mapi/mailconversionoptions/keeporiginalemailaddresses/) { get; set; } | Получает или задает значение, указывающее, берутся ли адреса отправителя и получателя из транспортных заголовков сообщения без изменений. Когда `false` (по умолчанию), они восстанавливаются из MAPI‑свойств сообщения. |
| [PreserveEmbeddedMessageFormat](../../aspose.email.mapi/mailconversionoptions/preserveembeddedmessageformat/) { get; set; } | Получает или задает значение, указывающее, остаются ли вложенные сообщения в формате MSG вместо преобразования в EML. По умолчанию `false`. |
| [PreserveRtfContent](../../aspose.email.mapi/mailconversionoptions/preservertfcontent/) { get; set; } | Получает или задает значение, указывающее, сохраняется ли тело сообщения в формате RTF в MailMessage. По умолчанию `false`. |
| [Timeout](../../aspose.email.mapi/mailconversionoptions/timeout/) { get; set; } | Получает или задает ограничение времени в миллисекундах для форматирования тела сообщения во время преобразования. По умолчанию 3000 (3 секунды). |

## События

| Имя | Описание |
| --- | --- |
| event [TimeoutReached](../../aspose.email.mapi/mailconversionoptions/timeoutreached/) | Происходит, когда форматирование тела сообщения занимает больше времени, чем [`Timeout`](./timeout/). |

## Замечания

Передайте экземпляр в [`ToMailMessage`](../mapimessage/tomailmessage/).

## Примеры

В следующем примере показано, как использовать MailConversionOptions для преобразования MapiMessage в MailMessage с пользовательскими настройками.

[C#]

```csharp
// Загрузите MapiMessage из файла
MapiMessage mapiMessage = MapiMessage.FromFile("message.msg");

// Создайте параметры конвертации с пользовательскими настройками
var conversionOptions = new MailConversionOptions()
{
    ConvertAsTnef = true,
    PreserveEmbeddedMessageFormat = true,
    PreserveRtfContent = true,
    KeepOriginalEmailAddresses = true,
    Timeout = 5000
};

// Обработайте событие тайм‑аута
conversionOptions.TimeoutReached += (sender, e) =>
{
    Console.WriteLine("Conversion timed out");
};

// Преобразуйте MapiMessage в MailMessage с пользовательскими параметрами
MailMessage mailMessage = mapiMessage.ToMailMessage(conversionOptions);

// Сохранить как EML
mailMessage.Save("output.eml", SaveOptions.DefaultEml);
```

[Visual Basic]

```csharp
' Load a MapiMessage from file
Dim mapiMessage As MapiMessage = MapiMessage.FromFile("message.msg")

' Create conversion options with custom settings
Dim conversionOptions As New MailConversionOptions() With {
    .ConvertAsTnef = True,
    .PreserveEmbeddedMessageFormat = True,
    .PreserveRtfContent = True,
    .KeepOriginalEmailAddresses = True,
    .Timeout = 5000
}

' Handle timeout event
AddHandler conversionOptions.TimeoutReached, Sub(sender, e)
                                                    Console.WriteLine("Conversion timed out")
                                                End Sub

' Convert MapiMessage to MailMessage with custom options
Dim mailMessage As MailMessage = mapiMessage.ToMailMessage(conversionOptions)

' Save as EML
mailMessage.Save("output.eml", SaveOptions.DefaultEml)
```

### См. также

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


