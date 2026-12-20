---
title: "Класс TnefLoadOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.TnefLoadOptions. Предоставляет параметры для управления тем, как экземпляры MailMessage загружаются из формата TNEF (Transport Neutral Encapsulation Format). Этот класс используется в основном для обработки вложений Microsoft Outlook TNEF winmail.dat, которые могут содержать форматирование Rich Text и встроенные объекты."
type: docs
weight: 19560
url: /ru/net/aspose.email/tnefloadoptions/
---
## TnefLoadOptions class

Предоставляет параметры для управления тем, как экземпляры [`MailMessage`](../mailmessage/) загружаются из формата TNEF (Transport Neutral Encapsulation Format). Этот класс используется в основном для обработки вложений Microsoft Outlook TNEF (winmail.dat), которые могут содержать форматирование Rich Text и встроенные объекты.

```csharp
public class TnefLoadOptions : LoadOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [TnefLoadOptions](tnefloadoptions/)() | Инициализирует новый экземпляр класса `TnefLoadOptions` с параметрами по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [MessageFormat](../../aspose.email/loadoptions/messageformat/) { get; } | Возвращает формат, который загружает этот объект параметров, определяемый его классом: EML, MSG, MHTML, HTML и т.д. |
| [PreferredTextEncoding](../../aspose.email/loadoptions/preferredtextencoding/) { get; set; } | Получает или задает кодировку, используемую для темы и тела сообщения независимо от того, что указано в сообщении. По умолчанию `null`: используется объявленная кодировка. |
| [PreserveEmbeddedMessageFormat](../../aspose.email/loadoptions/preserveembeddedmessageformat/) { get; set; } | Получает или задает значение, указывающее, сохраняют ли вложенные сообщения свой оригинальный формат (EML или MSG) при загрузке. По умолчанию `false`. |
| [RemoveSignature](../../aspose.email/loadoptions/removesignature/) { get; set; } | Получает или задает значение, указывающее, удаляется ли цифровая подпись из подписанного сообщения во время загрузки. |

## Замечания

Используйте этот класс с [`Load`](../mailmessage/load/) для загрузки данных TNEF. TNEF — это проприетарный формат Microsoft, используемый Outlook для инкапсуляции сообщений с форматированным текстом и вложений. Формат TNEF обычно встречается во вложениях winmail.dat, когда письма отправляются из Outlook клиентам, не использующим Outlook.

### См. также

* class [LoadOptions](../loadoptions/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


