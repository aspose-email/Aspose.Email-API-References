---
title: "Класс EmlLoadOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.EmlLoadOptions. Предоставляет параметры для управления тем, как экземпляры MailMessage загружаются из формата EML. Этот класс позволяет настраивать поведение загрузки для конкретных функций EML, таких как обработка вложений TNEF и сохранение вложенных сообщений."
type: docs
weight: 16140
url: /ru/net/aspose.email/emlloadoptions/
---
## EmlLoadOptions class

Предоставляет параметры для управления тем, как экземпляры [`MailMessage`](../mailmessage/) загружаются из формата EML. Этот класс позволяет настраивать поведение загрузки для конкретных функций EML, таких как обработка вложений TNEF и сохранение вложенных сообщений.

```csharp
public class EmlLoadOptions : LoadOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [EmlLoadOptions](emlloadoptions/)() | Инициализирует новый экземпляр класса `EmlLoadOptions` с параметрами по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [MessageFormat](../../aspose.email/loadoptions/messageformat/) { get; } | Возвращает формат, который загружает этот объект параметров, определяемый его классом: EML, MSG, MHTML, HTML и т.д. |
| [PreferredTextEncoding](../../aspose.email/loadoptions/preferredtextencoding/) { get; set; } | Получает или задает кодировку, используемую для темы и тела сообщения независимо от того, что указано в сообщении. По умолчанию `null`: используется объявленная кодировка. |
| [PreserveEmbeddedMessageFormat](../../aspose.email/loadoptions/preserveembeddedmessageformat/) { get; set; } | Получает или задает значение, указывающее, сохраняют ли вложенные сообщения свой оригинальный формат (EML или MSG) при загрузке. По умолчанию `false`. |
| [PreserveTnefAttachments](../../aspose.email/emlloadoptions/preservetnefattachments/) { get; set; } | Получает или задает значение, указывающее, сохраняется ли вложение TNEF (winmail.dat) в исходном виде вместо декодирования в его файлы. Значение по умолчанию — `false`. |
| [RemoveSignature](../../aspose.email/loadoptions/removesignature/) { get; set; } | Получает или задает значение, указывающее, удаляется ли цифровая подпись из подписанного сообщения во время загрузки. |

## Замечания

Используйте этот класс с [`Load`](../mailmessage/load/) для указания пользовательских параметров загрузки. Наследуется от [`LoadOptions`](../loadoptions/) и добавляет конфигурацию, специфичную для EML, через свойства, такие как [`PreserveTnefAttachments`](./preservetnefattachments/).

## Примеры

В следующем примере показано, как преобразовать EML в MSG.

[C#]

```csharp
// Инициализировать EmlLoadOptions
var emlLoadOptions = new EmlLoadOptions()
       {
               PreserveTnefAttachments = true,
               PreserveEmbeddedMessageFormat = true
       };

// Инициализировать MailMessage с EmlLoadOptions
using (MailMessage message = MailMessage.Load("TestEml.eml", emlLoadOptions))
{
	// Преобразовать EML в MSG
	message.Save("output.msg", SaveOptions.DefaultMsg);
}
```

[Visual Basic]

```csharp
' Initialize EmlLoadOptions
Dim emlLoadOptions = New EmlLoadOptions() With
{
             .PreserveTnefAttachments = True,
             .PreserveEmbeddedMessageFormat = True
       }

' Initialize MailMessage with EmlLoadOptions
Using message As MailMessage = MailMessage.Load("TestEml.eml", emlLoadOptions)
	' Convert EML to MSG
	message.Save("output.msg", SaveOptions.DefaultMsg)
End Using
```

### См. также

* class [LoadOptions](../loadoptions/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


